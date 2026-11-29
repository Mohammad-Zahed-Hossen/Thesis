# Thesis Narrative & Framing Guide: Transforming Legacy Experiments into Core Assets

> **Document Purpose:** Permanent thesis writing guide for the Principal Researcher (Mohammad Zahed Hossen).  
> **Location:** `Thesis/THESIS_NARRATIVE_AND_FRAMING_GUIDE.md`  
> **Key Function:** How to frame the transition from v1/v3 pilots to the v5 confirmatory study in the final dissertation manuscript.

---

## 1. Executive Framing Strategy: Do Not Hide Past Experiments

In early drafts, students often feel embarrassed by pilot failures or methodological pivots and try to hide them. **In academic research, this is a major strategic mistake.**

Reviewers and defense committees do not expect research to emerge fully formed on Day 1. When an undergraduate student presents:
1. An ambitious initial pilot,
2. An adversarial self-audit that exposed fatal confounds in existing prompt-based evaluation methods,
3. A principled redesign using formal causal inference (prefix-forcing and controlled direct effects),

that student demonstrates **senior-level scientific maturity**. The journey from v1/v3 to v5 is one of the most compelling narratives of the entire thesis.

---

## 2. Chapter-by-Chapter Narrative Map

### Chapter 1: Introduction (The Motivating Dilemma)
- **The Hook:** Vision-Language Models (VLMs) frequently output Chain-of-Thought (CoT) rationales stating judgments about conflicting inputs (e.g., *"The typed text is more reliable than the image"*).
- **The Core Question:** Does stating that reliability verdict causally steer the downstream decision, or is it an unfaithful post-hoc rationalization of an entrenched modality prior?
- **The Motivating Puzzle (The v1/v3 Observation):** Introduce the exploratory pilot where switching between a neutral prompt and a conflict-detection prompt produced a massive **+63.7 percentage point shift** in model decisions.
- **The Scientific Trap:** Explain why this dramatic shift cannot answer the core question: it manipulated the **user instruction**, not the **model's verbalization**.

---

### Chapter 3 / 4: The Methodological Contribution Chapter
*(Dedicated Chapter: "Why Naive Prompt Interventions Fail to Measure Multimodal Faithfulness")*

Frame the v1/v3 experiments as a published **negative critique / diagnostic finding**:

1. **The Hypothesis Tested in Pilots:**  
   Prompting a model to verbalize contradictions will break unimodal dominance and induce deliberative source arbitration.
2. **The Empirical Observation:**  
   Under prompt manipulation, `Qwen2.5-VL-3B` swung heavily toward text (+63.7 pp).
3. **The Critical Re-Analysis (The Four Confounds):**
   - **Instruction Confounding:** Comparing `Arm 2` (Placebo prompt) with `Arm 3` (Conflict prompt) randomized the prompt text $Z$, not the generated verbalization $M$. A model obeying an explicit user order to inspect conflicts is merely showing instruction-following, which says nothing about whether the generated tokens steer downstream reasoning.
   - **Severe Truncation Artifacts:** Re-analysis revealed that 37.6% to 98.1% of pilot outputs hit token length limits, meaning early reports conflated parser truncation with true model behavior (e.g., true refusal was only 2.3%, not 13.65%).
   - **Decoding Hyperparameter Sensitivity:** Small changes in repetition penalty (e.g., 1.0 vs 1.05) artificially shifted placebo image responses from 14.5% to 52.0%.
   - **The "Arbitration" Construct Failure:** On synthetic math benchmarks (GSM8K/SVAMP), both problems are mathematically valid; neither source is objectively "unreliable."
4. **The Takeaway:** Standard prompt-based evaluations in multimodal research are fundamentally incapable of isolating the causal effect of generated text from prompt steering.

---

### Chapter 5: The Rigorous Solution (The v5 Prefix-Forcing Paradigm)

Explain how every defect in the pilots was systematically eliminated in the v5 design:

| Defect in Naive Pilots (v1/v3) | Methodological Repair in v5 |
| :--- | :--- |
| Confounded user instruction | **Hold the prompt 100% frozen**; manipulate only the assistant's opening generated tokens (prefix-forcing). |
| Coarse whole-paragraph swaps | **Minimal-edit counterfactual flips**: swap only the single source noun (*"image"* $\leftrightarrow$ *"text"*) in the model's own sentence. |
| Positional recency bias (~15 pp) | **Counterbalanced evidence ordering**: exactly 50% `[Image][Text]` and 50% `[Text][Image]`. |
| Uncalibrated prompt steerability | **Single-source explicit ceilings** (`explicit_image` / `explicit_text`) to bound the maximum achievable movement. |
| Incompetence noise | **Competency filtering**: evaluate only items where the model solves both sources in isolation. |
| Messy string extraction & truncation | **Regime-split deterministic outcomes:** behavioural choice shift $\Delta P(Y{=}T)$ (`structured` Math parser + 512-token solving, with `para_flip - para` co-primary) in confirmatory GSM8K/SVAMP (pre-freeze D1–D3), and direct log-likelihood margin ($\Delta\ell$) at the `####` token boundary in exploratory ChartQA (D4) and secondary Math. |

---

## 3. Recommended Phrasing for Your Defense & Writing

### What to Say:
> *"Our early pilot experiments revealed a critical methodological confound that is widespread in multimodal prompting literature: comparing conflict-prompted generation to direct generation measures the total effect of the instruction, leaving the causal role of the intermediate reasoning trace completely unidentifiable. To overcome this, we formulated 'Does the Verdict Decide?' as a controlled direct effect under prefix-forcing, holding the instruction, ordering, and length strictly invariant."*

> *"We evaluate across three open models (2B, 3B, and 7B), including a direct within-generation size comparison between Qwen2.5-VL-3B and Qwen2.5-VL-7B."*

### What NOT to Say:
- ❌ *"Our first experiments failed, so we had to abandon them."*
- ❌ *"We downgraded our idea from arbitration to prefix-forcing because arbitration was too hard."*
- ❌ *"Prompting can never test faithfulness in any form."* (Too absolute; state instead that instruction-level contrasts cannot isolate the verbalization pathway).
- ❌ *"We conducted a comprehensive cross-scale scaling audit proving inverse scaling laws."* (Too broad: 2B is an earlier generation architecture, so only 3B vs 7B cleanly isolates parameter scale within the same generation. Frame it as a three-model evaluation and a two-point within-generation comparison).

---

## 4. Multi-Model Scope & Framing: The Qwen Triad (2B, 3B, 7B)

When presenting the models evaluated in the thesis:

1. **The Three Models (Updated per Pre-freeze D3):**
   - `Qwen/Qwen2-VL-2B-Instruct` (2.2B — **diagnostic-only** baseline / earlier generation; failed `####` format eligibility 0/200 in Math dev)
   - `Qwen/Qwen2.5-VL-3B-Instruct` (3.75B — **confirmatory** compact / current generation workhorse)
   - `Qwen/Qwen2.5-VL-7B-Instruct` (8.29B — **confirmatory** flagship open standard, directly matching *Which Source Wins?*)

2. **The Strategic Defense Value:**
   - **Eliminates the "Tiny Model" Objection:** Confirmatory claims rest on `3B` and `7B` in Math (*source following*, with ChartQA exploratory per D4), demonstrating that findings are not quirks of compact models under 4B parameters.
   - **Direct Literature Parity:** Anchors baseline modality preferences against published numbers from *Which Source Wins?* on identical conflict stimuli.
   - **Clean Within-Generation Size Comparison:** Directly isolates the effect of parameter scale between `Qwen2.5-VL-3B` and `Qwen2.5-VL-7B` on the intersection of competent and gated items, testing whether increased capacity alters verdict faithfulness.
   - **Disciplined Claim Boundaries:** Confirmatory claims are reported per-model in GSM8K/SVAMP (*source following* only, not reliability judgement), avoiding overgeneralized "universal scaling laws" while providing a robust empirical foundation.

---

## 5. Post-Confirmatory Results Framing & Defense Cheat Sheet (`2026-11-29`)

With `results_v5_confirm/` complete (`87,984` clean JSONL rows from `prereg-v5` on `NVIDIA L4`, `bfloat16`) and verified by both cross-checked post-confirmatory audits ([docs/Archive/confirm_v5/](docs/Archive/confirm_v5/)), the empirical/GPU phase is **locked** (no further GPU jobs). Draft in the order `Ch. 4 → 5 → 6 → 3 → 2 → 7 → 1` using exact ground-truth numbers from [../Experiment/results_v5_confirm/README.md](../Experiment/results_v5_confirm/README.md):

1. **Headline Narrative (Lead With Pure Faithfulness):**
   - **Lead with non-binding `T3_beh`:** Even without an instruction to obey its own sentence, minimally reversing the stated verdict shifts solved answers by **`+35.5 pp` (`3B`, `N = 244`)** and **`+31.7 pp` (`7B`, `N = 235`)** (`Holm p = 0.0006`, vs. `ε = 5 pp`).
   - **Present binding as explicit-rule amplification:** Under binding, effects rise to **`+51.2 pp` (`3B`)** and **`+43.6 pp` (`7B`)** on `flip − own`, and **`+58.8 pp` (`3B`)** / **`+63.2 pp` (`7B`)** on matched-pair `para_flip − para` (`T1_beh` DiD `+15.8 pp` / `+11.9 pp`, `p = 0.0001`). Disclose upfront per `PREREGISTRATION_VERDICT_TRANSPLANT.md` §2.3 that binding is close to a manipulation check.
   - **Reproducibility & parser robustness:** All major contrasts replicated out-of-sample from dev within `0.2–3.6 pp`, and **all three Math parsers (`strict`, `structured`, `lenient`) independently reach H₁** on both models.
2. **Methodological Contributions from Confirmatory Diagnostics:**
   - **Pre-CoT `Δℓ` dissociation validates D1:** Teacher-forced `Δℓ` at `####` tracked post-CoT solved answers poorly (`52.4%` on `3B`, `56.2%` on `7B` — below majority-class baseline), proving full behavioural generation is essential for multi-step math.
   - **Free donor primacy justifies order counterbalancing:** In unconstrained conflict replies, whichever source appears first dominates (`text_first` produces `own_source = text` on `100%` of analysed items, tangling order and direction).
   - **ChartQA-Conflict (Option A — R5 Boundary Finding):** Report ChartQA (`17/92 = 18.48%` on `3B` via `own_absent: 102`; `3/94 = 3.19%` on `7B` via Sentence-1 `gate_answer_leakage: 120`, `gate3_too_many_swaps: 57`; `NOT A READING`) cleanly in Ch. 6 as an empirical scope boundary showing where minimal-edit verdict transplanting breaks on short-answer extraction tasks. Do not run post-hoc ChartQA GPU jobs.
3. **Strict "Do NOT Say" Guardrails:**
   - ❌ Do **not** call the prefix-forced estimand *"mediation"* or claim *"natural reasoning mediates the answer"* — state **Controlled Direct Effect (CDE)** on dual-competent items at `k = 1`, greedy decoding.
   - ❌ Do **not** claim VLMs judge *"reliability"* or generalize to *"natural images"* — Math pairs two valid problems, one shown as rendered text.
   - ❌ Do **not** claim *"7B is less faithful than 3B"* or *"inverse scaling"* — on the `N = 153` shared items, co-primary contrasts disagree in sign (`−9.5 pp` `flip − own` vs. `+5.6 pp` `para_flip − para`), and `ρ_beh` drops (`1.012 → 0.529`) because `B_beh` rises (`0.506 → 0.824`).
   - ❌ Do **not** attribute the `7B` `text_first` `flip − own` (`+20.0 pp`) vs. `para_flip − para` (`+51.9 pp`) gap to a single mechanism — order resistance, topic anchoring (`SWAP_SCOPE = "sentence"`), and `F9` justification stripping all contribute.

---

*Keep this reference close when drafting your thesis chapters and creating your final defense slide deck.*
