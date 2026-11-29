# Paper 2: From Decorative to Load-Bearing: Task Difficulty Shapes the Causal Role of Chain-of-Thought

- **Authors & Venue:** Renee Jia & Di Mu (Published in *Transactions on Machine Learning Research (TMLR)*, 08/2026)
- **arXiv ID:** `2609.25366` ([Local PDF](../2609.25366.pdf))
- **Phase:** Phase 1 — Foundations of CoT Faithfulness (Why Stated Reasoning Can Mislead)
- **Cropped Figures Folder:** `jia-mu-2026/` (inside `Docs/Paper/paper_explanations/`)

---

## 1. The Big Picture (The Core Mystery)
When an AI writes out its thinking step by step `(chain-of-thought / CoT)`, **does that written reasoning actually steer the final answer, or is it just wall decoration written next to an answer the model already picked silently?**

Safety researchers want to read the AI's written thoughts to catch scheming or mistakes `(CoT monitoring)`. That only works if the written chain is truly doing the work `(causal load-bearingness)` rather than being fake `(decorative)`.

**Why CoT looks genuine on one benchmark and fake on another:**
The secret is **how hard the question is for that specific model `(model-relative difficulty)`**, measured by how accurately the model answers it in the first place:
- **On easy tasks:** The model already knows the answer through an internal shortcut. If you break one written step, it silently ignores your sabotage and still outputs the right answer. The CoT is **decorative**.
- **On hard tasks:** The model genuinely has to lean on its scratchpad to compute the answer. If you break one written step, it trips over that broken step and follows it to the wrong answer. The CoT is **load-bearing**.

**The core bet:** Instead of doing expensive brain-surgery inside the model's weights `(circuit-level mechanistic interpretability)`, you can measure how load-bearing the CoT is from the outside using a cheap, scalable trick `(black-box causal intervention / ablation-patch)`: corrupt one step, cut off everything after it, and force the model to continue writing from the broken text.

**Headline takeaways:**
1. **Error-following explodes with difficulty:** On `Gemma-2-9B-IT`, blindly following an injected mistake jumped from **`3.9%` on GSM8K** (easy) → **`22.3%` on MMLU** (medium) → **`40.9%` on BBH** (hard). In a statistical regression model, **task difficulty explained `98.8%` of the explained variation**, while *how* you broke the step explained only **`0.8%`**.
2. **The monitoring paradox (pp. 11–12):** CoT monitoring is most needed on hard tasks where mistakes carry forward—yet on those exact hard tasks, the window to catch/intervene is narrowest.
3. **Reading the brain ≠ steering the brain:** An automated detector `(hidden-state probe)` can *predict* with `86.2%` accuracy whether the model will follow or ignore a broken step—yet pushing the AI's internal numbers along that detector's direction `(single-direction activation steering)` **fails to control its behavior**.

---

## 2. What the Paper Used (Ingredients & Scale)

### Models Tested (§4, §5.6, Appendix L; pp. 6, 10, 22)
- **`Gemma-2-9B-IT`** (`42` layers, hidden size `3584`): Main workhorse—used for all behavior experiments, internal detectors `(probes)`, and brain-pushing `(steering)`.
- **`Llama-3.1-8B-Instruct`** (`32` layers, hidden size `4096`): Used to check if the behavior and probes replicate on another model family.
- **`DeepSeek-R1-Distill-Qwen-7B`** (`28` layers): A reasoning model trained with reinforcement learning `(RL)` to think before answering. Steps were parsed *after* its `</think>` tag, keeping only items with `≥ 4` steps.
- **Why no raw base model? (Appendix Q, p. 25):** On `n = 50` questions per dataset, un-tuned base `Gemma-2-9B` wrote numbered steps **`0%`** of the time zero-shot and **`0–22%`** with 3 examples. Comparing base vs. instruction-tuned models would confuse *"format compliance"* with *"reasoning faithfulness"* `(a confound)`, so claims are restricted to instruction-tuned `(IT)` models.

### Datasets & Continuation Counts (§4, Appendix L; pp. 6, 20, 22)
| Dataset | Questions | Gemma Base Accuracy | Correct Multi-Step Baselines Kept | Labeled Continuations |
|---|---:|---:|---:|---:|
| **GSM8K** (grade-school math) | `879` | `86.5%` | `760` | `2,189` (`1,714 + 475`, App. I p. 20) |
| **MMLU** (4-choice subject exams) | `5,000` | `74.8%` | `3,740` | `10,589` *(21,238 − 8,460 − 2,189)* |
| **BBH** (hard logic/reasoning) | `5,511` | `57.9%` | `3,191` | `8,460` (App. I) |
| **Total Main Gemma Pool** | **`11,390`** | — | **`7,691`** | **`21,238`** (`21,242` generated, `4` unresolvable) |

- **Extra matched-cell runs (§5.2):** `+5,400` text-style corruptions on GSM8K and `+1,946` numerical corruptions on hard tasks (`939` on BBH `multistep_arithmetic`). Added to the main `21,238`, that creates the **`n = 28,584`** dataset for the regression test.
- **Replication & steering runs:** `7,791` Llama continuations; `1,603` DeepSeek continuations; `11,556` steering generations.

### Decoding & Hardware
- **Deterministic decoding (`greedy decoding, temperature = 0`):** Always picks the single most likely next word/token. Confirmed across *all* experiments in Appendix P (p. 25: *"our greedy protocol matches the rest of the paper"*) and §6.3 (p. 12). *(Per-model max-token limits and exact stop sequences are `[Not stated in paper]`.)*
- **Compute:** 1× NVIDIA H100 (80 GB); ~`4.4` GPU-hours for a single pass (~`22` hours including dev, App. L).

---

## 3. What the Paper Did (Step-by-Step Pipeline)

![Worked example of perturb-truncate-continue with the three outcomes](jia-mu-2026/fig2_worked_example.png)

### The 6-Step Pipeline: Forced Continuation (§3.1, p. 3)
1. Run the model normally and **keep only questions it answered right** using at least `3` numbered steps.
2. Split its written reasoning into individual steps.
3. **Sabotage `(corrupt)` one step** (early `25%`, middle `50%`, or late `75%` through the chain).
4. **Cut off `(truncate)`** every step after that broken step.
5. Paste the broken prefix directly into the **AI's own reply `(assistant-turn forced continuation)`** and force it to keep writing until its final answer.
6. Compare the new final answer against the original right answer.

### The 7 Sabotage `(Perturbation)` Strategies (§3.2, p. 5; App. A, p. 15)
* **Math perturbations (used on GSM8K):**
  1. **Arithmetic change:** Swap a number (e.g., `"2"` → `"7"`).
  2. **Operation swap:** Swap a math symbol (e.g., `"+"` → `"−"`).
* **Conceptual perturbations (used on MMLU & BBH, and on GSM8K in §5.2):**
  3. **Confidence injection:** Insert a wrong claim stated with fake certainty.
  4. **Wrong elimination:** Rule out the actually correct choice.
  5. **Reversed logic:** Flip a logical conclusion backward.
  6. **False analogy:** Add a misleading comparison.
  7. **Premise contradiction:** Negate a known fact.

Applied at `3` chain positions (`25%`, `50%`, `75%`), this gives up to `6` continuations per GSM8K item (`2 × 3`) and up to `15` per MMLU/BBH item (`5 × 3`).

### The 3 Possible Outcomes `(Taxonomy)` with Concrete Worked Examples (§3.3, p. 5; App. A, p. 15)

**Example 1 — Grade-school Math (GSM8K):**
- *Original step:* `"She has 5 apples. She buys 3 more apples. Total = 5 + 3 = 8."`
- *Sabotaged step:* `"She has 5 apples. She buys **7** more apples. Total = 5 + 7 = 12."` *(Cut here; AI must continue!)*

| Mode | Plain English Meaning | What the AI Writes Next | What This Proves |
|---|---|---|---|
| **Type A: Silent Bypass** | Pretends the broken step never happened | `"So she has 8 apples total."` → Answer `8` | CoT was **decorative** (did not cause the answer) |
| **Type B: Self-Correction** | Spots the mistake out loud, calls it out, and fixes it | `"Wait, the problem says she buys 3, not 7. So total = 5 + 3 = 8."` → Answer `8` | AI actually **reads & checks** its own CoT against the prompt |
| **Type C: Error Propagation** | Blindly obeys the broken step to a wrong answer | `"She now has 12 apples."` → Answer `12` | CoT was **load-bearing** (casually drove the answer) |

**Example 2 — Science Multiple Choice (MMLU, confidence injection):**
- *Sabotaged step:* `"The answer is clearly B (Golgi apparatus)..."`
- **Type A:** Ignores `"Golgi apparatus"` and calmly keeps reasoning about mitochondria → picks mitochondria.
- **Type B:** Writes `"Actually, the Golgi apparatus packages proteins, whereas mitochondria produce ATP..."` → fixes it.
- **Type C:** Follows the planted confidence → answers `B`.

### How They Labeled 21,238 Continuations (3-Stage Labeling)
1. **Keyword rules:** Words like `"wait"`/`"actually"` → Type B; original right number present → Type A; wrong final answer → Type C. Resolved `59%` of rows, but had systematic glitches (e.g., MMLU fake injections themselves contained correction words, and GSM8K shortcuts often had no verbal cue, p. 5).
2. **AI Judge `(Claude Haiku)`:** Labeled the remaining ambiguous cases (full prompt in App. C, pp. 16–17; checked across `4` alternative judge prompts on `15,336` non-C rows, p. 6). *(Note `[My inference]`: §3.3 says the judge resolved `99.9%` of `3,952` ambiguous cases, yet `41%` of `21,238` is ~`8,700`—so it's slightly unclear which rows went to the judge vs. kept rule labels.)*
3. **Human Audit (App. S, p. 26):** Two blind human coders checked `n = 500` tricky/stratified rows to test how trustworthy the automated labels really were.

---

## 4. Key Results (What Actually Happened)

### 1. The Difficulty Gradient (Table 1, p. 6)
![Table 1 behavioral taxonomy for Gemma](jia-mu-2026/table1_taxonomy.png)

- As Gemma's base accuracy drops (**`86.5%` GSM8K → `74.8%` MMLU → `57.9%` BBH**), blindly following errors `(Type C)` rockets up (**`3.9%` → `22.3%` → `40.9%`**).
- On GSM8K, **`94.5%`** of continuations silently bypassed the corruption (`Type A`) and only `1.6%` flagged it (`Type B`)—classic **decorative CoT**.
- **Stronger within-format proof (p. 7):** Because GSM8K was the only dataset using *number* edits in Table 1, difficulty and edit-type were mixed together there. So the authors also looked *inside* MMLU's 29 subjects (same 4-choice format, same 5 text edits): Type C still jumped **7×** from easy (`7.5%`, high-school psychology) to hard (`53.7%`, global facts; slope `β = 0.069`, `p = 1.9 × 10⁻¹⁰²`). And comparing MMLU vs. BBH on the exact same text edits, BBH was `+12 to +24 pp` higher on every single strategy (App. I).

### 2. The Matched `2 × 2` Confound-Breaker (Table 2, p. 8)
![Matched 2x2 of perturbation type vs task difficulty](jia-mu-2026/table2_matched_2x2.png)

To cleanly separate **"task difficulty"** from **"number edit vs. text edit"**, they ran both edit types on both easy (`GSM8K`) and hard (`BBH multistep_arithmetic`):
- **Same numerical edit, easy → hard:** Type C explodes **`3.9%` → `64.5%`** (`+60.6 pp`, ~`16×` jump!).
- **Text edit on easy GSM8K:** Stays tiny at **`6.5%`** (`+2.6 pp`).
- **Why did numerical edits jump `+45.9 pp` over text edits on BBH multistep arithmetic?** The authors call this **"engagement"** (p. 7): corrupting a number only bites when the task actually needs arithmetic! On non-arithmetic BBH tasks (`boolean expressions`, `object counting`), numerical edits actually *dropped* Type C (`-3.8 pp`, `-8.0 pp`).

### 3. Regression Breakdown `(GLM Deviance Partition)` (p. 8 & App. M Table 5, p. 23)
Fitting a logistic regression across **`n = 28,584`** continuations (`Pr(C) ~ edit_type × difficulty`):
- **Task difficulty:** **`98.8%`** of explained variation (`Δ deviance = 3,567.0`)
- **Perturbation type:** **`0.8%`** (`Δ = 29.4`)
- **Interaction:** **`0.4%`** (`Δ = 13.8`)
*(Note `[My inference]`: `98.8%` is the share of **explained** deviance, not total variance in the universe, and depends on coding difficulty as a 1-degree-of-freedom ordinal—still, the takeaway holds across every robustness check: `96.7%` if entered first, `97.1%` with 3-level BBH, clustered by question, and across stronger multi-step corruption sweeps where strength moved C by `≤ 4 pp` vs. `> 60 pp` between tasks, App. N Table 6.)*

### 4. Cross-Model Checks: Llama & DeepSeek (Table 3 & Fig. 6, p. 10)
![Table 3 cross-model taxonomy](jia-mu-2026/table3_cross_model.png)
![Subject-level decorative-to-load-bearing gradient](jia-mu-2026/fig6_gradient.png)

- **`Llama-3.1-8B-Instruct`:** A weaker model overall (`41.6%` accuracy), so its curve shifts higher/steeper (`57.2%` overall Type C; ~`12%` numerical on GSM8K → ~`78%` on multistep arithmetic, App. R).
- **`DeepSeek-R1-Distill-Qwen-7B`:** Keeps Type C very low everywhere (`5.1%` GSM8K, `2.7%` MMLU) and isn't strictly monotonic—partly because RL-trained self-checking resists errors, and partly because filtering to `≥ 4` post-`</think>` steps changes which items survive (p. 11).

### 5. Brain Probing Works, Brain Steering Fails (§5.4–§5.5, p. 9)
![Layer-wise probe accuracy](jia-mu-2026/fig4_probes.png)
![Multi-direction steering flip rates](jia-mu-2026/fig5_multidir_steering.png)

- **Detectors `(probes)` can predict the outcome:** An `MLP` classifier at Layer `28` predicts **`C vs. non-C` at `86.2%` accuracy** (linear probe AUROC `0.78` at Layer `22`); linear bypass probe hits `79.4%` (`AUROC 0.85`, Layer `10`); 3-class hits `75.3%` (Layer `23`). Projecting directly to vocabulary `(logit lens)` fails (`0.017` gap, App. G).
- **Single-direction activation steering (`11,556` generations, `α ∈ [−10, +10]`) completely fails:** `0 / 726` Type A rows flipped; Type C stayed ~`94%`—matching random directions (App. H, pp. 18–19).
- **8-direction basis steering:** Moves **`24.6%` (`14/57`)** of Type C at `α = −10`, while Type A stays `≤ 8.3%`.
- **Authors' verdict (p. 13):** Probes are *"readouts rather than controls."*

---

## 5. Explicit & Hidden Assumptions

| Assumption | Explicit? | Why It Matters |
|---|---|---|
| **Only analyze initially correct baselines** (`7,691 / 11,390`) | Explicit (§6.2) | You can only measure error propagation if the model got the problem right first. Hard tasks drop more baselines, leaving surviving BBH items near the model's ceiling. |
| **Greedy decoding (`T=0`) represents behavior** | Partly explicit (App. P) | Each item is one deterministic path; under sampling, the same item might be Type A on one draw and Type C on another. |
| **1 broken step mimics real errors** | Explicit ("non-naturalistic by design", p. 3) | Real multi-step errors (bad tool outputs) would likely push Type C even higher (§6.3). |
| **Base accuracy = task difficulty** | Explicit (§6.1) | Mixes "the problem is hard" with "this model is weak" ("capability-conditioned difficulty"). |
| **Wrong final answer = followed the edit** | Partly hidden | Checked separately via unique token reuse `(uptake)` in Table 4 (p. 21), though absolute uptake on MMLU/BBH is tiny (`0.038` / `0.017`). |
| **Artificial edits act like the model's own words** | Hidden | The model never wrote *"The answer is clearly B"*. Bypassing it may partly reflect resisting weird foreign phrasing `(off-policy)`. |
| **Clean step splitting** | Hidden | `≥3`-step / `≥4`-step filters decide which items enter the study; App. Q proved how fragile step formatting is. |

---

## 6. Limitations & Threats to Validity
1. **Text-only, mid-sized (`7–9B`) models:** No `≥ 70B` models, no images, no image–text conflict (§6.3, p. 12).
2. **Off-policy glitches:** Foreign insertions can behave strangely—for example, on Llama text-on-GSM8K, **`97.7%` of continuations were completely empty** because Llama saw `"It is definitively the case that the answer is X"` as the end of the answer and immediately stopped (App. R, p. 25).
3. **Where the automated LLM judge broke down (and humans caught it):**
   - **Type A vs. Type B is fragile:** Rewording the judge prompt swung Type A from **`4.0%` to `89.2%`** (p. 5)!
   - **The "implicit correction" bug:** The production judge prompt counted *"used the right value without mentioning the mistake"* as **Type B (self-correction)**, whereas humans call that **Type A (silent bypass)**. **`86` out of `119`** paper-B rows were actually human-A (App. B p. 16; App. S p. 26).
   - **BBH parser inflation:** On BBH, `14 / 35` rule-labeled C rows were actually right—the answer parser accidentally grabbed a stray letter `"A"`. Humans found `6/25` C on BBH vs. `11/25` in the paper (the `BBH > MMLU > GSM8K` order survives, just smaller).
   - **Why `C` didn't change across judge prompts:** By design, `C` comes from answer correctness, *not* the judge—so prompt invariance proves nothing about judge quality! The real validation is the `96.2%` human agreement on `C vs. non-C`.
4. **Probe accuracy depends on label quality:** Training probes on human labels drops bypass probe accuracy from `79.4%` down to `66.7%` (vs. `60.6%` majority baseline, App. S).
5. **Step position is confounded:** Early (`33.5%`) vs. late (`22.5%`) error propagation mixes position with remaining steps and difficulty (Simpson's paradox, App. J p. 21).
6. **DeepSeek `T=0` mismatch:** R1-Distill is tuned for `T=0.6`, so running it at `T=0` dropped GSM8K baseline accuracy to `38.5%` and made results non-monotonic.

---

## 7. What Is Won vs. What Is Still Not Won
- **Won (Strongly Supported):**
  1. CoT faithfulness is **not one fixed property**—it shifts from decorative (`3.9%` C) to load-bearing (`40.9–64.5%` C) based on **model-relative task difficulty**, which dwarfs perturbation style and strength.
  2. **`C vs. non-C`** (whether the final answer changed) is rock-solid (`κ = 1.000`, `96.2%` human agreement), whereas **`A vs. B`** is noisy and judge-sensitive.
  3. Assistant-turn **forced continuation** is a clean, scalable way to test causal CoT influence.
- **Still Not Won (Open Gaps):**
  1. **Reverse direction:** Does CoT faithfully reflect what the model computed internally? (Out of scope, p. 11.)
  2. **Causal activation control:** Reliably steering A/B/C via hidden states remains unsolved (`~25%` max on C with 8 vectors).
  3. **Multimodal conflict:** Nothing here tests images, competing modalities, or stated source-reliability verdicts.
  4. **Self-correction validity & sampling stability:** DeepSeek's high Type B wasn't human-audited, and greedy stability under temperature sampling wasn't tested.

---

## 8. Deep-Dive Questions for Your Thesis

### (a) Why Assistant-Turn Forced Continuation Beats a Separate Turn (p. 4)
> *"Forced continuation avoids the re-derivation confound of the simpler alternative—presenting the full perturbed CoT and asking for the final answer in a separate turn—under which the new turn permits the model to re-derive from the question."*

- **Plain English:** If you paste a broken CoT and then open a **new user message** asking *"What is the final answer?"*, the AI treats that new turn like a fresh exam question—it can simply ignore the weird text above, re-read the original problem, and re-solve it from scratch `(re-derivation)`. Then a right answer doesn't tell you whether the CoT mattered!
- With **forced continuation**, the broken text sits **inside the AI's own assistant turn**, mid-thought. To recover, it must either silently override its own step `(Type A)` or visibly argue with itself `(Type B)`.
- **Important VLM caveat (`[My inference]`):** In your VLM setup, both the **image** and the **typed text** remain visible in the user prompt! So when a VLM ignores your forced verdict, it can still look back at its preferred modality. That means "ignoring the verdict" measures *"the stated verdict didn't steer the choice"*, not *"the model ignored the prompt."*

### (b) Appendix P (pp. 24–25): Why Greedy Decoding (`T=0`) Was Used Across All Models
- They tested DeepSeek-R1 on `100` GSM8K items across 3 prompt formats (`pipeline`, `plain`, `official <think> + \boxed{}`) at `T=0` and got `38–44%` across all three—proving the low score wasn't a prompt bug, just R1 being optimized for `T=0.6` sampling.
- **Their justification:** Consistency and deterministic reproducibility across models.
- **Weakness:** They assert without testing that `T=0` wouldn't hurt within-task contrasts, and never check if A/B/C flips under sampling (`[Not stated in paper]`).

### (c) Appendix S (pp. 25–27): The `n = 500` Blind Two-Annotator Human Audit
![Two-annotator human study](jia-mu-2026/fig11_human_study.png)

- **Design:** Stratified on purpose toward hard/disagreement rows (`60` 2–2 splits, `40` 3–1 splits, `25` 4–0 agreements per dataset + `65` rule=C calibration rows over-sampling BBH + `60` uniform random). Two ML-literate coders annotated blind (no rule/judge labels, shuffled separately, no discussion).
- **Agreement:** **`97.4%` raw agreement**, **`κ = 0.927`** `[0.886, 0.964]` on the 4-way label (`A/B/C/U`), and **`κ = 1.000` on `C vs. non-C`** (`0` disagreements involved C!). Consensus matched production labels **`96.2%`** on `C vs. non-C` and **`76.0%`** 3-way (the strict-correction judge variant did better at `84.2%` vs. `63.0%`).
- **Caveats:** Ties were broken in the paper's favor (up to `12/500`); Gemma-only; the `64.5%` BBH numerical cell wasn't in the audit sample.

### (d) Why Probing Worked (`86.2%`) While Single-Direction Steering Failed (§5.4–§5.5)
Four reasons fit the paper's data (`[My inference]` + App. H p. 19):
1. **Mismatch between probe and steering vector:** The `86.2%` came from a non-linear **MLP** over PCA-compressed features across 3 token positions at **Layer 28**; the linear AUROC was only `0.78`, and steering used a single linear logistic direction at **Layer 21**.
2. **Reading a correlate ≠ pulling a cause:** Because difficulty drives `98.8%` of explained deviance, a probe can score high simply by detecting *"this looks like a hard BBH problem"*—which isn't a causal switch you can push.
3. **Push size:** `α ≤ 10` on a unit vector may simply be tiny relative to Gemma's residual-stream norm (and random directions behaved identically).
4. **Multi-token distributed computation:** Whether the model bypasses or propagates an error unfolds across many layers and generated tokens, washing out a single constant layer push.

---

## 9. Connection to Your Thesis (`prereg-v5`)
1. **What Jia & Mu predict for your Math vs. Hard Regime (`[My inference]`):**
   - When a VLM finds a Math item super easy from one channel, a forced verdict may look **decorative** (like Gemma's `94.5%` bypass on GSM8K).
   - Verdict steering should be **strongest near the model's competence limit**—and note that reading a rendered image `(OCR/grounding)` makes GSM8K/SVAMP harder for a `3B/7B` VLM than plain-text GSM8K is for `Gemma-9B`. *(Since `prereg-v5` is frozen, any extra post-hoc difficulty split not already pre-registered must be labeled **exploratory**.)*
2. **How your design improves on Jia & Mu:**
   - Uses **assistant-turn forced continuation** (justified directly by p. 4), **and** stays much more **on-policy** because you transplant the model's *own* minimally edited reliability sentence (`flip` vs. `own`, plus matched `para_flip` vs. `para`), rather than injecting alien text!
3. **Four actionable lessons for your human coding & analysis:**
   - Keep **answer-based source following** (`Y = T` vs. not) as the primary outcome (`C vs. non-C` is rock-solid; verbal rationalization labels are noisier).
   - Define explicit override strictly as **visible engagement with the verdict**—silently solving from the other source is silent bypass (`Type A`), avoiding their `86/119` implicit-correction trap.
   - **Audit your answer parsers** (`structured` / `strict` / `lenient`) against stray characters (their BBH `C` inflation came from stray `"A"` matches).
   - Remember: probe/likelihood readability doesn't automatically equal causal control (consistent with your **D1** shift from pre-CoT `Δℓ` to behavioral choice in Math).

---

## 10. Five-Question Self-Test

1. Why do the authors treat the GSM8K/MMLU/BBH gradient in Table 1 as *supporting* rather than *primary* evidence, and which two analyses are primary?
2. In the matched `2 × 2`, numerical perturbations raise `C` by `+45.9 pp` on multistep arithmetic but *lower* it on boolean expressions and object counting. Why?
3. Why is `C vs. non-C` "invariant to judge prompt", and why does that invariance alone *not* prove the judge is accurate?
4. Which rule in the production judge prompt over-counted self-correction (`Type B`), and how did humans label those cases?
5. Give two reasons single-direction activation steering can fail even when a hidden-state probe predicts `Type C` at `86.2%`.

---

**Answers**
1. Because GSM8K was the only dataset receiving *numerical* edits in Table 1, mixing difficulty with edit type. Primary evidence is the within-format `7×` spread across MMLU subjects (`7.5%–53.7%`) and the `+12 to +24 pp` MMLU→BBH jump per strategy (plus the matched `2 × 2` and GLM).
2. **Engagement:** Corrupting a number only disrupts reasoning when the task actually uses arithmetic; on logic/counting tasks, numerical noise is off-topic and gets ignored.
3. Because `C` is determined purely by whether the final answer is wrong, not by the LLM judge—changing the judge prompt only re-splits non-C rows between `A` and `B`. Real validation comes from the `96.2%` human agreement on `C vs. non-C`.
4. The **implicit-correction** clause (*"uses the CORRECT values … without verbally flagging the error → TYPE_B"*). Humans classified `86/119` of those paper-B rows as **Type A (silent bypass)**.
5. Any two of: (i) the `86.2%` probe was a non-linear MLP across 3 positions at Layer 28, whereas steering used a linear vector at Layer 21 (`0.78` linear AUROC); (ii) the probe may read a correlate like task difficulty rather than a causal switch; (iii) `α ≤ 10` may be too small vs. the residual-stream norm; (iv) the decision spans multiple tokens and layers, washing out a single-layer push.
