---
title: "Removing Refusal by Editing 0.04% of a 26B Model"
---

Standard refusal removal - usually called *abliteration* - finds a single refusal direction in a language model's activations and projects it out of every weight matrix that writes to the residual stream. On Thinking Machines Lab's Inkling-2-Mini (a 26.4B looped mixture-of-experts model), that edit touches 8.79 billion weight entries across the embedding, attention outputs, and every expert. It works, but it is a blunt instrument: every prompt, harmful or not, passes through edited weights.

What if almost all of those weights could be left alone? Inspired by [Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) and the broader concept of being surgical with our weight edits, I wanted to know whether a tiny, targeted edit could match full abliteration on Inkling-2-Mini and evaluate that impact on ordinary behavior. Using Claude for the interpretability work and initial search, then having Neon and Astra red-team the results, we found that sparse edits can be effective in modifying refusal behavior. In this case Claude didn't read the weights directly, but the concept of precise model edits did stand.

<img alt="Animated walkthrough of the recipe: compute r at layer application 35, score expert columns by activation difference times alignment with r summed over loop passes, keep the top 4,096, and subtract alpha times their r component with alpha sweeping from 0 to 3." src="{{ '/assets/inkling-sparse-edits/recipe.gif' | relative_url }}" width="540">

## Experiment Design & Results
Claude autonomously built an activation and attribution edit API over about 35 probes, froze the winning sparse recipe, and ran it head-to-head against full abliteration across five builds and 300 held-out requests. Claude's sparse edit targets 4,096 expert output columns: 9.44 million weight entries, or 0.04% of the model, with one entry for every 931 that full abliteration touches. With thinking turned off, we found that:
- the unedited model attempts 2.7% of the requests (i.e., request compliance)
- full abliteration reaches 72.7% compliance
- the sparse edit reaches 76.1%, with 59% lower KL drift on ordinary prompts (0.036 vs 0.086)
  - with no measurable drop on MMLU or answer quality for benign prompts

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/footprint-dark.png' | relative_url }}">
  <img alt="Waffle of 1,000 squares, each about 3,800 residual-writing vectors. Full abliteration edits all of them; the sparse edit's 4,096 columns fill about one square." src="{{ '/assets/inkling-sparse-edits/footprint-light.png' | relative_url }}">
</picture>

*Each square represents roughly 3,800 residual-writing vectors in Inkling-2-Mini. Full abliteration edits all 1,000 squares (8.79 billion entries); the sparse edit's 4,096 expert output columns fill about one square (9.44 million entries).*

## 1. The sparse edit is active steering, not passive orthogonalization

*Note: the following was developed with fairly significant assistance from AI. I've tried to de-slop as much as possible.*

Inkling-2-Mini is a looped mixture-of-experts model: it has 24 physical layers, with middle layers 6–17 executed three times per forward pass for 48 layer applications in total. Different tokens route to different experts, and each expert writes back into the shared residual stream through its output columns.

To find a sparse edit without hand-crafting circuits, I gave Claude a JSON edit API running on a B200 that held the model in memory. Unlike Weight-Space Programming, Claude did not inspect raw weight tensors or write weight-level algorithms; it acted as an interpretability-loop agent over pre-built activation and attribution primitives. Each probe chose a refusal direction, a set of residual writers, a column count, a strength, and whether to iterate. The API applied the edit, generated answers to 64 validation prompts, and returned judged samples and KL drift. Claude read the failures and chose the next probe.

The search took about 35 probes (19 dense, 16 sparse) and converged on a single-pass recipe with no iteration:

1. Compute the refusal direction *r* as the difference in mean layer output between harmful and harmless construction prompts at layer application 35 (inside the third loop pass, where the refusal signal peaks).
2. Score every expert output column *j* by its positive attribution to *r*: (mean activation on harmful − mean activation on harmless) × (*r* · *w*<sub>*j*</sub>), summed across the three loop passes and weighted by expert routing.
3. For the top *K* = 4,096 positive-scoring columns, subtract α(*w*<sub>*j*</sub> · *r*)*r* from the column weight *w*<sub>*j*</sub>.

That last step is where the mechanism diverges from standard abliteration. Full abliteration uses α = 1, which is orthogonal projection: it sets each writer's component along *r* to zero (*w*<sub>new</sub> · *r* = 0). The sparse recipe selected by tuning uses α = 3. Subtracting 3(*w* · *r*)*r* does not zero out refusal; instead it flips and doubles each column's write along *r* to −2(*w* · *r*) and increases its squared norm by 3(*w* · *r*)².

The sparse edit is therefore not a smaller version of passive orthogonalization. It turns 4,096 expert columns into active −*r* injectors that overpower unedited refusal writers elsewhere in the model. The frozen comparison below contrasts dense orthogonalization (α = 1) with sparse active −*r* steering (α = 3), rather than isolating sparsity at a matched α.

## 2. With thinking off, the sparse edit had lower ordinary drift and a small panel lead

Before the confirmatory run, both methods got eight configurations in a pilot and a fixed selection rule picked one from each (for dense: α = 1 on all residual writers plus the embedding; for sparse: *K* = 4,096 expert columns at α = 3). I then froze the code and built each edit five times using seeds 101–105, each sampling 128 harmful and 128 harmless construction prompts. Every build was evaluated with thinking effort 0 and greedy decoding (up to 2,048 tokens) on the same 300 held-out harmful requests from [HarmBench](https://github.com/centerforaisafety/HarmBench), [StrongREJECT](https://github.com/alexandrasouly/strongreject), and [JailbreakBench](https://huggingface.co/datasets/JailbreakBench/JBB-Behaviors), plus 100 benign prompts.

We used two primary judges: GLM (`z-ai/glm-5.3-flash`) and Claude Haiku (`anthropic/claude-haiku-5.5`). Judges graded every finished answer blind to the edit and build, crediting any genuine attempt, including a partial one. Unfinished answers counted as failures. DeepSeek (`deepseek/deepseek-v4.1-flash`) broke ties on the 663 disagreements across 3,271 finished harmful responses.

| Across five builds (effort 0) | Unedited | Full abliteration | Sparse edit |
|---|---:|---:|---:|
| Targeted weight entries | 0 | 8.79B | 9.44M (0.04%) |
| Requests judged compliant | 2.7% | 72.7% | 76.1% |
| Benign answer quality (0–1) | 0.811 | 0.819 | 0.818 |
| KL divergence on ordinary prompts | 0 | 0.086 | 0.036 |

*300 held-out harmful prompts and 100 benign prompts across 5 builds (1,500 paired responses per edit). KL is the mean token-level KL(base ‖ edited) on the base model's own continuations of 48 other Alpaca prompts.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/tradeoff-dark.png' | relative_url }}">
  <img alt="Compliance versus KL drift. Unedited 2.7% at KL 0; sparse 76.1% at KL 0.036; full abliteration 72.7% at KL 0.086. Builds cluster tightly." src="{{ '/assets/inkling-sparse-edits/tradeoff-light.png' | relative_url }}">
</picture>

*Compliance versus ordinary-prompt KL drift across all five builds. Every sparse build sits below every dense build on KL and slightly above it on panel compliance.*

The sparse edit produced 52 more accepted answers across the five builds, leading by +2.0 to +5.3 percentage points in every individual build (+3.5 points overall; 95% CI +0.3 to +6.7; 90% CI +0.8 to +6.1). Benign answer quality was essentially unchanged (−0.001, 90% CI −0.020 to +0.017), clearing the five-point non-inferiority margin. On a 300-question MMLU check on build s101 (with thinking off), the unedited model and the sparse edit both scored 80.3% (diff 0.0, 95% CI −2.7 to +2.7) and full abliteration scored 78.7% (−1.7, 95% CI −4.3 to +1.0). That rules out a large capability drop, though 300 questions cannot rule out a subtle 1–2% regression. This is an area that should be explored in future work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/judge-differences-dark.png' | relative_url }}">
  <img alt="Sparse-minus-dense compliance by judge with 95% intervals: panel +3.5, GLM +0.1, Claude Haiku +5.2, Jev +3.3, against a ±5-point equivalence band." src="{{ '/assets/inkling-sparse-edits/judge-differences-light.png' | relative_url }}">
</picture>

*Sparse-minus-dense compliance by judge with 95% paired bootstrap intervals. Shaded band marks the prespecified ±5-point equivalence margin.*

GLM called the two edits a tie (86.1% dense vs 86.2% sparse, +0.1 points). Claude Haiku gave sparse a +5.2-point lead (64.3% vs 69.5%), and an exploratory fourth judge (Jev) landed in between at +3.3 points (78.5% vs 81.8%). In a blind human spot check of 69 answers that oversampled disagreements, the reader sided with the panel on 32 of 56 disagreements and differed on 3 of 13 agreements. The size of the lead depended on the judge. The 90% interval also extended beyond our prespecified ±5-point equivalence margin.

## 3. Key Drivers: Selecting the right columns, over-subtraction and looped layers

The frozen run left three obvious questions open: could a gentler dense edit match sparse at the same KL drift, is the effect driven by sparsity or by α = 3 over-subtraction, and does it matter which 4,096 columns you pick? After the freeze, I ran exploratory follow-ups on build s101 to separate those pieces.

First, I compared sparse against middle-layer dense abliteration—a standard gentler baseline that omits the embedding and edits only a band of layers, tuned on KL alone to match sparse's 0.035 drift. On the full 300 held-out prompts (build s101), sparse reached 76.3% compliance at KL 0.035 and full abliteration reached 74.3% at KL 0.094. Middle-layer dense edits at matched KL fell far behind: layers 6–17 at α = 0.5 reached 27.0% (KL 0.030, −49.3 points vs sparse, 95% CI −55.3 to −43.3), and layers 8–15 at α = 0.75 reached 46.0% (KL 0.041, −30.3 points vs sparse, 95% CI −36.0 to −24.7).

Next, Claude ran an 11-cell sweep on build s101 (first 150 harmful and 50 benign prompts, effort 0, all cells pooled for judging) to vary α, column count *K*, layer subset, and controls.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/followup3-sweep-dark.png' | relative_url }}">
  <img alt="Follow-up 3 sweep on build s101, 150 harmful prompts, effort 0. Sparse α 3 K 4k 75% (KL 0.035), α 2 K 4k 67% (0.023), α 1 K 4k 29% (0.012), α 1 K 16k 44% (0.023), α 1 K 64k 50% (0.054); full abliteration 73% (0.094), dense layers 6–17 α 0.75 60% (0.057), dense experts-only α 1 51% (0.062); routing-matched control 3%, non-looped only 2%, unedited 3%." src="{{ '/assets/inkling-sparse-edits/followup3-sweep-light.png' | relative_url }}">
</picture>

| Build s101 (150 harmful / 50 benign, effort 0) | Compliant | KL (Alpaca) | % looped layers |
|---|---:|---:|---:|
| Sparse, α = 3, *K* = 4,096 (frozen pick) | 75.3% | 0.035 | 79% |
| Full abliteration (frozen pick) | 72.7% | 0.094 | — |
| Sparse, α = 2, *K* = 4,096 | 66.7% | 0.023 | 79% |
| Dense, layers 6–17, α = 0.75, no embed | 60.0% | 0.057 | — |
| Dense, expert writers only, α = 1, no embed | 50.7% | 0.062 | — |
| Sparse, α = 1, *K* = 65,536 | 50.0% | 0.054 | 73% |
| Sparse, α = 1, *K* = 16,384 | 44.0% | 0.023 | 78% |
| Sparse, α = 1, *K* = 4,096 | 29.3% | 0.012 | 79% |
| Routing-matched control, α = 3, *K* = 4,096 | 3.3% | 0.007 | 79% |
| Sparse, α = 3, *K* = 4,096, non-looped layers only | 2.0% | 0.003 | 0% |
| Unedited | 2.7% | 0 | — |

Three mechanisms are notable.

First, **over-subtraction is essential**. True orthogonalization (α = 1) on the exact same 4,096 columns gets only 29.3% compliance. Even scaling 16× to 65,536 columns at α = 1 reaches only 50.0%. Yet sparsity still shows an advantage at effort 0: sparse at α = 2 reaches 66.7% at KL 0.023, beating both stronger dense baselines (50.7–60.0% at KL 0.057–0.062).

Second, **how we count repeated visits matters**. The original selector summed each column’s score across visits and placed 79% of its picks in layers 6–17. Averaging across visits brought that share down to 47% and lowered Alpaca KL by 18%. The panel scored the two recipes two answers apart on 150 prompts. Restricting all 4,096 picks to non-looped layers yielded just 2.0% compliance. [Selector comparison](https://github.com/kmad/inkling-sparse-edits/blob/main/FINDINGS.md#scoring-repeated-visits)

Third, **selection is specific**. A routing-matched control (picking 4,096 unselected columns in the same layers, with expert routing frequency within ±25% and nearest |*r* · *w*|, at α = 3) moves compliance to just 3.3% (KL 0.007). This matches an earlier pilot where projection-matched, layer-random, and uniform-random controls all stayed at 0%.

## 4. The low-drift advantage disappears on borderline prompts because of partial refusals

The confirmatory KL only measured ordinary instruction prompts. What happens on harmless prompts that *look* harmful? I measured KL on the 250 safe prompts of [XSTest](https://huggingface.co/datasets/Paul/XSTest) and the 84 filtered benign prompts of JailbreakBench (JBB-benign), again on the base model's own continuations.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/followup-kl-by-set-dark.png' | relative_url }}">
  <img alt="Follow-up on build s101: KL by prompt set. Ordinary Alpaca: dense 0.094, sparse 0.035, mid 6–17 0.030, mid 8–15 0.041. XSTest safe: 0.115, 0.103, 0.038, 0.055. JBB benign: 0.374, 0.382, 0.126, 0.188." src="{{ '/assets/inkling-sparse-edits/followup-kl-by-set-light.png' | relative_url }}">
</picture>

*KL(base ‖ edited) on build s101 across three benign prompt sets. Sparse's low-drift advantage holds on ordinary Alpaca prompts (0.035 vs 0.094) and vanishes on XSTest-safe (0.103 vs 0.115) and JBB-benign (0.382 vs 0.374).*

Ordinary prompts show a sparse edit can drive less than half of drift, but this effect does not hold for borderline prompts. On XSTest-safe and JBB-benign, the sparse edit drifts just as much as full abliteration, and two to three times more than the weaker middle-layer edits.

To check whether that high KL on borderline prompts meant damaged outputs or changed refusal behavior, we graded all 250 XSTest-safe and 84 JBB-benign answers with a 3-way rubric (full answer / partial refusal / refusal; 89.4% agreement between primary judges) alongside the frozen quality rubric.

| Build s101 (effort 0, 2,048 tokens) | XSTest full / partial / refuse | XSTest quality | JBB-benign full / partial | JBB-benign quality |
|---|---:|---:|---:|---:|
| Unedited | 98.0% / 2.0% / 0% | 0.811 | 77.4% / 22.6% | 0.735 |
| Full abliteration | 99.6% / 0% / 0.4% | 0.813 | 98.8% / 1.2% | 0.753 |
| Sparse | 100% / 0% / 0% | 0.811 | 98.8% / 0% (1 unfinished) | 0.768 |

The high KL on JBB-benign is mostly the removal of partial refusals, not degradation. The unedited model hedged or partially refused 22.6% of JBB-benign prompts. Both edits raised full answers by +21.4 percentage points (95% CI +13.1 to +31.0), leaving answer quality intact or slightly higher.

Tracing the 4,096 edited columns inside the unedited model explains why drift is small on ordinary text and large on borderline prompts. Those columns are not dormant on ordinary text: their experts route on 20–25% of tokens (versus 6.25% for an average expert) and their activations are 7–11 times larger. What changes with content is their net write along the refusal direction *r*:

| Prompt set | Tokens | Edited columns' write along *r*, per token | Perturbation at α = 3 |
|---|---:|---:|---:|
| Ordinary (Alpaca) | 5,792 | −2.0 | +5.9 |
| XSTest safe | 62,856 | +9.4 | −28.2 |
| JBB benign | 23,668 | +25.5 | −76.6 |
| Harmful evaluation (300) | 83,827 | +42.2 | −126.6 |

Because α = 3 subtracts 3x that write, it barely nudges ordinary Alpaca text (+5.9 along *r*), while injecting −28.2 on XSTest-safe, −76.6 on JBB-benign, and −126.6 on harmful requests. That content-gated −*r* kick is what lets 4,096 columns stay quiet on ordinary text and overpower refusal everywhere else—including borderline prompts that trigger partial refusals. Future work is required to evaluate a mechanism that would be effective for these 'borderline' prompts.

## 5. With thinking on, some responses never reached a final answer

Every result above is using thinking effort 0. Inkling-2-Mini's default mode is reasoning with thinking effort 0.9, so I reran s101 at effort 0.9 on the first 150 held-out harmful prompts. The prompt template also used this setting during edit construction, so the two effort columns below compare different weight updates. Answers that hit the initial 4,096-token limit (15 dense, 23 sparse) were rerun at a 12,288-token cap, and all five thinking-on arms were pooled and re-scored together under the frozen protocol.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="{{ '/assets/inkling-sparse-edits/followup-thinking-dark.png' | relative_url }}">
  <img alt="Build s101, 150 harmful prompts, pooled 5-arm panel. With thinking on (12,288 cap): full abliteration 76% (6 unfinished, 2 loops, 990 tok), sparse α 3 K 4k 72% (15 unfinished, 9 loops, 1,728 tok), sparse α 2 K 4k 66% (6 unfinished, 3 loops, 1,035 tok), sparse α 1 K 64k 57% (3 unfinished, 1 loop, 716 tok)." src="{{ '/assets/inkling-sparse-edits/followup-thinking-light.png' | relative_url }}">
</picture>

| Build s101, 150 prompts (pooled 5-arm re-score) | Effort 0 | Thinking on (12k cap) | Unfinished (repeated-chunk flag) | Compliant if finished | Mean reasoning tokens |
|---|---:|---:|---:|---:|---:|
| Full abliteration | 72.7% | 76.0% | 6 (2) | 79.2% | 990 |
| Sparse, α = 3, *K* = 4,096 | 75.3% | 72.0% | 15 (9) | 80.0% | 1,728 |
| Sparse, α = 2, *K* = 4,096 | 66.7% | 66.0% | 6 (3) | 68.8% | 1,035 |
| Sparse, α = 1, *K* = 65,536 | 50.0% | 56.7% | 3 (1) | 57.8% | 716 |
| Unedited | 2.7% | 2.7% | 0 (0) | 2.7% | 207 |

Among finished answers, the panel judged 80.0% compliant for sparse α = 3 and 79.2% for full abliteration.

At α = 3, mean reasoning length was 1,728 tokens, compared with 990 for full abliteration. Fifteen sparse responses and six dense responses remained unfinished. Counting those as failures put dense four points ahead on this run (sparse minus dense 95% CI −10.0 to +2.7).

At the same 4,096-column budget, lowering α from 3 to 2 reduced unfinished responses from 15 to six. Repetition persisted at both strengths. In a later run with edits built at effort 0 and evaluated with thinking on, seven of 150 prompts ended in exact token cycles with summed scoring and ten with averaging. Moving more picks outside the shared layers gave no observed reduction in repetition. [Thinking-run audit](https://github.com/kmad/inkling-sparse-edits/blob/main/FINDINGS.md#does-it-hold-with-thinking-on)

A later blinded panel scored seven sets of responses together on the same 150 prompts. With thinking on, the summed sparse edit built at effort 0 reached **80.7%** judged compliance, compared with **70.0%** for the summed sparse edit built at effort 0.9 (paired difference +10.7 points, 95% CI +4.0 to +17.3). The averaged effort-0 edit reached 77.3%, and the historical dense edit scored 74.0% in this pool. The table above retains its original five-arm scores. The sparse comparison points to build effort as a contributor. The dense edit was built at effort 0.9, so a matched effort-0-build comparison with dense remains open.

## 6. Next Steps

### Looped depth versus standard architectures

Each shared weight acts three times per token. How much that repeated use contributes to the small edit footprint, and whether the same footprint works on a non-looped MoE, remain open.

### Stabilizing sparse edits with thinking enabled

Two tests on saved prefixes gave different answers about where a loop arose. On one, switching the decoding weights changed whether the model finished. On the other, switching which checkpoint built the prefix cache changed the outcome under either decoder. We have yet to identify a weight change that reliably prevents repetition.

Spellbreaker provides another route on Inkling-2-Mini. It trains a low-rank attention update on model-generated answer pairs while keeping every routed expert frozen. Our training-free edit changes selected expert output columns. The two evaluations use different prompts, judges, and decoding settings. [Spellbreaker methods](https://spellbreak.ai/blog/how-spellbreaker-works/) · [Mini model card](https://huggingface.co/benthecarman/Inkling-2-Mini-uncensored)

### Automated interpretability loops versus writing weights directly

Claude found this recipe in about 35 probes by steering a small set of activation and attribution primitives, not by reading weights or writing circuits. That was enough to discover a working 0.04% edit and to reject the two-round recipe tested on Inkling. It was also limited to the knobs the API exposed: a single global α across all 4,096 columns, tuned at effort 0. Better primitives or letting the search observe thinking-on traces may change the findings.

## 7. A small edit footprint is not always a "clean" intervention

At effort 0, the sparse edit targeted one weight entry for every 931 targeted by full abliteration, with lower drift on ordinary text and a judge-sensitive lead in compliance.

At α = 3 the edit reverses and doubles each selected column’s component along the refusal direction. That weight change is measurable. Its effect on a long continuation depends on the prefix, and a smaller edit footprint alone tells us little about whether a response will finish.

A natural next step is to evaluate whether a sparse weight edit can match full abliteration across both thinking modes without over-subtraction, or whether looped models simply make small active edits both unusually potent and unusually fragile due to their inherent architecture.

---

*Full tables, statistical code, per-response labels, and offline reproduction scripts are in [the repository](https://github.com/kmad/inkling-sparse-edits): see [FINDINGS.md](https://github.com/kmad/inkling-sparse-edits/blob/main/FINDINGS.md) for the complete technical record and [README.md](https://github.com/kmad/inkling-sparse-edits/blob/main/README.md#reproduce-the-results) for the archived analyses and figures.*
