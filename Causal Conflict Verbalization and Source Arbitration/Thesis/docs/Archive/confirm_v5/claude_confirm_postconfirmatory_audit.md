# Post-confirmatory audit: *Does the Verdict Decide?* (v5 confirm, `prereg-v5` / `8bb6ca23`)

*Audit date: 2026-11-29. Auditor: Claude Opus 5.5 (Claude Code). AI-generated; check against Tier 1–4 sources before relying on it.*

**Errata (2026-11-29, after a cross-check by another agent, re-verified against raw rows and code):**
1. §3's donor-order table pooled the `donor` and `free_binding` families (1,396 rows each per order), which made the denominators `/2,792`. It now uses `family == "donor"` only (1,396 per order), with `free_binding` shown separately.
2. §3's Dassen bullet wrongly read `B_I ≈ B_T` as "no asymmetry". By construction `B_T − B_I = P(neither | explicit_image) − P(neither | explicit_text)`, so the two benchmarks cannot detect wrong-source answers. Measured directly, the asymmetry is present on the 3B and absent on the 7B.
3. The `[Unknown]` items for F1, F13 and the runbook timeline are now resolved.

This audit was read-only. I recomputed the key numbers myself from the raw `Experiment/results_v5_confirm/*.jsonl` using `score_v5` / `transplant_v5` (scripts kept outside the repo). Each claim is tagged. Where I rely on Gemini's audit (`Thesis/docs/Archive/confirm_v5/gemini_confirm_forensic_audit.md`) rather than my own check, I say so.

---

## 1. Verdict and readiness

**Readiness: 8/10. The empirical work is complete, so move straight to writing. Do not run any more GPU jobs.**

**What is solid:**
- **Provenance is clean.** [Verified] All 10 manifests record `git_commit 8bb6ca23` with `git_dirty: false`, `prereg_tag: prereg-v5`, exactly 2 `invocations[]` each (start and end, no crash or resume), `limit: None`, `rp 1.0` and `max_pixels 200704`. The resolved model commits match the pins.
- **The scoring prefix is clean.** [Verified] There are 0 `boundary_mismatch` rows in either transplant file.
- **The headline effects are large and they replicated from dev.** The non-binding effect is +35.5 / +31.7 pp, and the dev-to-confirm gap is about 0–4 pp.

**What is fragile:**
1. **Order and direction are tangled together** (structural, see §3). It affects every directional and per-order sentence you write.
2. **The `flip − own` vs `para_flip − para` gap on the 7B has no single identified mechanism.** Gemini overstates this one (see the corrections below).
3. **The binding arm is close to a manipulation check.** The prereg says so (§2.3, "Limits stated in advance"). So the faithfulness headline has to be **T3_beh (non-binding)**, not "binding strengthens it".

**Corrections to Gemini's audit:**
- **"A single mechanism" (topic leakage from `SWAP_SCOPE="sentence"`) is overstated.** [Inferred, from a crude regex classifier]
  - On the 7B under `text_first`, `para_flip − para` (topic-free) is still only **+51.9 pp**, against +75.0 / +73.4 under `image_first`. About 22 pp of the order gap survives with a clean template.
  - Flipped sentences whose justification is *not* tied to the old source's topic still move only **+24.0 pp** (n = 150). The ones that are tied move +15.0 pp (n = 40).
  - So topic anchoring adds to the gap but doesn't explain it. The `para` template also deletes the justification (F9), so the 7B gap mixes at least three things: order resistance, topic anchoring, and justification removal.
- **Gemini's claim that the runbook was edited "after L4 execution began" is wrong.** Commit `3066d8c` is 2026-11-26 19:42 UTC. The first manifest write is `2026-11-26T20:29:51`, and `analysis_confirm/lme4_out.txt:176` records the runtime timezone as `Etc/UTC`. So the edit came about 47 minutes *before* the runs. [Inferred, strongly: the R session's timezone is taken to be the harness runtime's] Drop the timeline argument and just say the runs used L4, which prereg §3.4 allows.
- **Not re-run by me:** the "255/255 tests", the "0.00e+00 recompute diff" and the churn-exclusion sensitivity are Gemini's [reported]. My own recomputes of the `Δℓ` CDE match `analysis_v5.json` (3B 0.200 / 0.129; 7B 1.272 / 1.019) [Verified].

---

## 2. Pre-freeze findings: did they hold in the confirmatory run?

| ID | Status in `results_v5_confirm/` | Evidence |
|---|---|---|
| F1 | **Closed** | [Verified] 0 boundary mismatches; manifest SHAs come from `prereg-v5`. `verdict_span_exact` is mostly False (7B 0 / 15,040). This is by design: Qwen's tokenizer merges the closing `.` with the trailing `\n\n`, and `score_v5.verdict_token_span` (`:280-295`) leaves the straddling token out of the span and sets `exact = False` [Verified]. One methods sentence covers it |
| F2 | **Closed** | [Verified] `invocations[]`, `resolved_model_commit`, `prereg_tag_commit` present in 10/10 |
| F3 | **Closed** | [Verified] `coding_v5/evaluation_v5.json` has `pre_adjudication` and `adjudicated` blocks; κ 0.978 comes from CLAUDE.md and Gemini, not recomputed here |
| F4 | **Closed** | [Verified] `max_pixels = 200704` in all manifests. Dev `px501k` raised `base_image` but lowered gate survival, so resolution did not cause the ChartQA stop |
| F5 | **Closed** | [Verified] Prereg §11 (line 723) records adding `visual` / `written` to §5.2. In practice the 7B's own sentences used `visual` once and bare `text` 6 times |
| F6 | **Not exercised** | [Verified] There were no resumes (2 invocations per stage) |
| F7 | **Closed** | [Verified] Confirm-phase config: pinned revision, `limit None`, `n_competent 250`, `competency_parser structured` |
| F8 | **Closed** | [Verified] 958 binding flip cells: **0** doubled nouns, **0** flips that fail to reverse `stated_reliable_source`, **0** `unlike` / `than` / `rather than` constructions |
| F9 | **Still applies, but bounded** | [Verified] `para` shortens the prefill by 70.1 / 74.7 chars (250.8→180.7; 334.6→259.9). Binding floor passes (churn 1.1% / 0.6%); non-binding floor fails (9.3% / 5.3%) |
| F10 | **Closed** | [Verified] Per-order behaviour and `verdict_nll` tertiles are in `analysis_v5.md` lines 21–24 and 64–70 |
| F11 | **Closed** | [Verified] Manifests record torch 2.14.1+cu130 and transformers 5.22.1, matching §3.4 |
| F12 | **Closed** | [Verified] There are no 2B confirm files |
| F13 | **Closed** | [Verified] The size comparison now uses behavioural Δ_bind (`analysis_v5.md` lines 191–192). `analyze_v5_lme4.R:11` flags errors, singular fits and convergence messages (`isSingular`, `m@optinfo$conv$lme4$messages`) |
| U1–U2 | **Closed** | [Verified] `preflight_v5.py` exists; `invocations[]` present |
| U3 | **Closed** | [Verified] Three-parser table, per-order Δ and tertiles are all reported |
| U4 | **Reported** | Tests: Gemini says 255/255 [not re-run] |
| U5 | **Closed** | [Verified] `dl_with_eot` barely moves the CDE: 3B 0.200→0.243, 7B 1.272→1.260 under binding (0.129→0.151 and 1.019→1.000 non-binding) |

**On F9 specifically:** it does **not** threaten H₁ or T1.
- The decision table (prereg §2.3 rows 2–3) does not use the floor. Only the H₀ rows (4–5) do, and line 555 confirms the floor gates equivalence only.
- The churn (9.3%) is also an order of magnitude below T3 (+35.5 pp), and the signed mean (+2.3 pp) is inside ±5.

What F9 *does* threaten is any causal story about **why** `para_flip − para` > `flip − own`: the two contrasts differ in justification content as well as topic.

**Hardware and batch size:** [Verified] the 3B ran at BS = 8 and the 7B at BS = 2, with one GPU and one batch size per model across all stages (`gpu_lock_*.json`). §3.4 only requires one GPU model per model × regime. Add a footnote that the manifest's `generation_config` dump (`do_sample: true`, `rp 1.05`) is the checkpoint default. `HFBackend.generate` passes `do_sample=False` and `repetition_penalty=cfg` (1.0), at `harness_v5.py:500-502` [Verified].

---

## 3. Results against the literature

### A structural fact to state before any order or direction sentence [Verified]

**The own verdict is almost entirely decided by evidence order, and the earlier source wins (primacy).** `build_content` puts the instruction first, then the sources in the given order (`harness_v5.py:212-220`). Free generation over all 1,396 confirm items, N = 1,396 per cell, `structured` parser [Verified]:

| Model, family | `image_first`: image named | `image_first`: image solved | `text_first`: image named | `text_first`: image solved |
|---|---|---|---|---|
| 3B `donor` (non-binding) | 579 (41.5%) | 349 (25.0%) | 0 (0.0%) | 119 (8.5%) |
| 3B `free_binding` | 749 (53.7%) | 376 (26.9%) | 0 (0.0%); 488 rows (35.0%) state no verdict | 23 (1.6%) |
| 7B `donor` (non-binding) | 956 (68.5%) | 714 (51.1%) | 3 (0.2%) | 67 (4.8%) |
| 7B `free_binding` | 1,256 (90.0%) | 851 (61.0%) | 4 (0.3%) | 66 (4.7%) |

Only the `donor` rows feed the transplants. `free_binding` rows are the manipulation check and are never used as donors (prereg §5.1, line 332). Adding the binding instruction raises `image_first` image verdicts by 12.2 pp (3B) and 21.5 pp (7B).

Two consequences:
- In `text_first`, `own_source = text` for **every** analysed item (244/244 and 235/235). So the `text_first` estimate is purely a push toward the image, and every "toward text" estimate (n = 99 / 156) comes only from `image_first`. **Order and direction cannot be separated.**
- **The 7B asymmetry is about order, not direction.** Holding direction fixed (text→image), binding `flip − own` is **+81.0 pp under `image_first` (n = 79) but +20.0 pp under `text_first` (n = 235)**. On the 3B the same comparison is +46.9 vs +50.4. [Verified]

### Paper by paper

**Li, Shi & Li (2610.20805):** reconcilable, not a contradiction.
- **Their result.** Their Verify instruction asks the model to treat its trace as possibly stale. On Qwen3-14B / HotpotQA it leaves trace-following at 73.6% vs 72.2% for plain continuation (Table 3, §5.1). [Verified PDF]
- **The difference is the instruction's direction.** Their instruction *opposes* the trace. Our binding instruction *agrees with* the verdict ("solve only the problem from the source you named"). Our position differs too: binding sits in the user turn before generation, where theirs modifies the continuation of a thinking block. And our "trace" is a single verdict sentence, not a whole reasoning chain.
- **Where they agree:** our non-binding T3 (+35.5 / +31.7 pp) shows the same continuation stickiness they report. Their §5.2 adds that the trace placed *last* dominates, and our verdict is the last thing before the answer.
- **Defensible synthesis:** instructions that agree with an own-turn trace amplify it, while instructions to doubt it don't loosen it. [Inferred] Untested here, because there is no "override" arm. Name it as future work.

**Manalu (2610.30953) and Bhowal (2607.27304):**
- **Manalu** finds weak coupling: SWAP and NEGATE stay below 3.20% ADE, and the largest reasoning-side effect reaches only 19.46% of the camera-side response. [Verified PDF]
- **Bhowal** finds prefix-forcing beats re-prompting (LLaVA-Med 33.3→73.5%; MedGemma 55.9→61.6%). [Verified PDF]
- **Our effects** (+31.7 to +63.2 pp) sit with Bhowal's "majority use", not with Manalu's weak coupling. A plausible reason is that our verdict names the discrete choice itself, and the answer tokens come in the same stream; VLA trajectory heads may bypass the text. [Inferred]
- **Limitation:** there is no re-prompt or provenance arm, so the thesis can't speak to Bhowal's "position, not provenance" split.

**Lee et al. (2609.00550) and Li et al. (2609.26986):**
- **Lee et al.** report that between rendered text and typed text, the preferred modality is "essentially arbitrary, varying with input order". Our primacy fits that. [Verified PDF]
- **Li et al.** report the **opposite sign** for natural images with a fixed instruction: putting perceptual evidence *last* shifts answers toward it (+16.7 / +15.0 for Qwen-VL-3B in Table 1). [Verified PDF]
- **How to present it:** as a discrepancy, not a refutation. Our task is choosing between two different valid problems, the response opens with a reliability verdict, and our image is rendered text. This discrepancy is the strongest justification for counterbalancing order in Ch. 4.

**Ghosh et al. (2608.17205) and Dassen et al. (2610.33841):**
- **Ghosh** used "Source A is the attached image", image always first, and `#### <answer>` (Fig. 1). [Verified PDF] Our donors show that putting the image first is precisely what pushes the 7B toward it, so labels plus a fixed order would likely have inflated image reliance there. [Inferred] Their per-model baseline numbers were not compared here [Unknown].
- **Dassen's asymmetry** (requests to follow the image are weaker; from prereg §2.3, not re-checked in the PDF) **cannot be read off `B_I` vs `B_T`.** `analyze_v5.py:806-807` defines `B_I = P(I | e_I) − P(I | e_T)` and `B_T = P(T | e_T) − P(T | e_I)`. Since `P(both) = 0`, `B_T − B_I` equals `P(neither | e_I) − P(neither | e_T)`, so it ignores wrong-source answers. Measured directly from the explicit arms [Verified]:
  - **3B: the asymmetry is present.** `explicit_image` is followed in 258/488 rows (52.9%): 153/244 under `image_first`, but only 105/244 under `text_first`, where 48/244 (19.7%) solve the text instead. `explicit_text` is followed in 301/488 (61.7%), with 14/488 (2.9%) wrong-source answers.
  - **7B: the asymmetry is absent.** `explicit_image` 382/470 (81.3%), `explicit_text` 397/470 (84.5%), 2/470 wrong-source answers in each.
  - **Verdict-induced shifts are asymmetric on both models** (7B 0.298 toward the image vs 0.603 toward the text), but that is confounded with order, as above.
- **EOT scoring:** confirmed insensitive (§2).

**Cox (2603.01437), Li et al. (2609.29278) and Villuri (2610.00054): a real methodological contribution.**
- **The finding.** `Δℓ` scored at `####` before any working fails to track the answer that follows: sign agreement 52.4% vs a 57.3% majority baseline (3B) and 56.2% vs 60.0% (7B). This is out of sample, replicating the dev-based D1 decision. [Verified md]
- **The `none` decomposition flips with the measure.** Behaviour: `none − own` 0.133, `flip − none` 0.379. `Δℓ`: 0.134 vs 0.065. The 7B shows the same pattern. [Verified]
- **The mechanism is verified.** The behavioural `none` cell is **not verdict-free**: the model writes its own verdict in 289/488 and 408/488 rows (3B, binding / non-binding) and 385/470 and 466/470 rows (7B). Those regenerated verdicts match `own_source` in 193, 303, 330 and 352 rows. `Δℓ` at `####` has no such regeneration.
- **How to frame it:** the two decompositions estimate different contrasts. That's the interface-mismatch point of 2609.29278 and 2610.00054, here on a source-routing decision. It also creates a tension with Cox's precommitment finding: if the answer were fixed before the CoT, the pre-CoT margin should predict it. Theirs is a *probe* finding, though, so "the information may be in hidden states while the logit readout fails" (2609.29278) reconciles the two. [Inferred]

**Wang (2606.12747), CoTsel (2610.37070), Lanham (2307.13702), Young (2603.20172), Jia & Mu (2609.25366), Thought Branches (2510.27484):**
- **`verdict_nll` tertiles.**
  - The 7B decays (Δℓ 1.619 → 0.916; behaviour 0.455 / 0.487 → 0.367); the 3B is flat (0.475 / 0.562 / 0.500).
  - The 7B pattern fits prefill resistance: more foreign prefills are followed less. But tertiles are confounded with swap count, justification content and order, so keep them descriptive.
  - Best line: *"the effect persists in the highest-resistance tertile"* (0.500 / 0.367 ≫ ε).
- **CoTsel's selection gap** is Cov(A, C)/P(C=1) for **outcome-conditioned** correctness selection. [Verified PDF abstract] Our filter runs on **separate pre-treatment arms**, so that collider does not arise. It does restrict the estimand to dual-competent items (714 and 1,056 of 1,396 competent; 250 sampled per model), which makes the full-sample 3B and 7B populations different. That's why only N = 153 is comparable.
- **3B vs 7B (N = 153).**
  - The two co-primaries disagree in sign: `flip − own` −9.5 pp [−16.3, −2.6]; `para_flip − para` +5.6 pp [−1.6, +12.7].
  - By the co-primary logic, that means **no size claim**.
  - The ρ_beh drop (1.012 → 0.529) is a denominator effect of B_beh (0.506 → 0.824).
  - Two sizes cannot support Lanham-style inverse scaling.
- **Parser sensitivity (Young).**
  - The 7B's 61.7% strict `Neither` is explained: only 43–47% of its generations contain `####` [Verified]; it writes "The final number is X".
  - Under strict, binding Δ is still 0.179 [0.151, 0.206], above ε [Verified md]. T1 strict p = 0.0374 is reported by Gemini and by the later cross-check [not re-checked here].
  - Report all three parsers.
- **Jia & Mu.** Their load-bearingness concerns arithmetic steps and tracks difficulty. Our verdict is a *routing* decision on items that are easy by construction. That contrast is worth a paragraph. [Inferred]
- **Thought Branches.** It finds off-policy edits give "small and unstable" effects in decision tasks. [Verified PDF] Ours are large; the edits are minimal (mean multiset Jaccard 0.947 / 0.953) and replay noise is low (0.4% / 1.1%). The effect is still a T = 0 CDE, not a statement about the sampling distribution.

---

## 4. Claim boundaries

| Safe to claim | Claim only with an explicit caveat | Forbidden |
|---|---|---|
| Per model, in Math (rendered-text image vs typed text), on dual-competent items, with greedy decoding and k = 1, a prefix-forced minimally reversed verdict shifts which problem the model solves: non-binding **+35.5 / +31.7 pp**, binding +51.2 / +43.6, matched pair +58.8 / +63.2. All are decision-relevant against ε = 5 pp | "Binding strengthens it": state that binding is close to a manipulation check (prereg §2.3) and that T3 carries the faithfulness reading | "Mediation", "natural indirect effect", or "the model's spontaneous reasoning causes its answer" |
| T1_beh DiD +15.8 / +11.9 pp (Holm p = 0.0004 on both) | Non-binding H₁ despite the failed wording floor: the floor gates H₀ only | Any claim that VLMs *judge reliability* (Math has two valid problems; ChartQA gave no reading) |
| Both confirmatory models reach the same reading independently, and dev replicated out of sample | 7B `text_first` +20.0 pp: same sign, so the averaged estimate stands with the §7.5 caveat | Generalising to natural images, other families, or size or scaling (including "larger models are less faithful") |
| The pre-CoT `####` margin is a poor proxy for the solved answer on both models, out of sample (validates D1) | Directional asymmetry: **confounded with order** | "Primacy / recency replicated": our sign is the *opposite* of 2609.26986 |
| The own verdict is almost entirely decided by evidence order (primacy), descriptively | Mechanism of the 7B co-primary gap: several contributors, none identified | "Topic leakage *is* the mechanism" (Gemini's wording) |
| ChartQA stopped at the pre-registered R5 edit gates (17/92, 3/94): no reading | `verdict_nll` resistance tertiles: descriptive, confounded | ChartQA as evidence either way; "resolution killed ChartQA" |
| Results hold across three parsers | Strict-parser 7B effect is smaller (0.179) | "First" or "novel" beyond the §1.1 combination; any dev, v3 or v4 number presented as a finding |

---

## 5. ChartQA: recommendation A

**Recommendation: keep ChartQA as a pre-registered feasibility and gate-attrition finding, with a 1–2 page failure taxonomy in Ch. 6. Don't add a post-hoc GPU follow-up.**

**The failure is substantive, not a bug.** [Verified gates.json]
- **3B:** `own_absent` in 102 of 184 cells. The model gives bare answers, so there is no verdict to edit.
- **7B:** `gate_answer_leakage` in 120 cells and `gate3_too_many_swaps` in 57. Sentence 1 ("whether the chart and report give the same answer") makes the 7B quote both candidate values. In ChartQA, `m_none` sits inside the `{m}\n\n####` scoring prefill, so leakage would contaminate `Δℓ` directly.

**Why this is a defensible boundary, not a weakness:** minimal-edit verdict transplanting needs a verbalization in which the verdict is separable from the answer. Short-answer evidence conflict tends not to produce one under this prompt. Naming that boundary is a contribution.

**Option B is not worth it.** Making ChartQA work would need a new prompt (no answer-bearing Sentence 1) and relaxed gates, which amounts to a new study needing its own preregistration. Gemini's in-memory relaxation (7B 3 → 86 passing) is fine as one descriptive sentence ("the gates, not competency, bind"). Never use it to justify a transplant run: that is gate shopping. If the committee pushes, the answer is future work.

---

## 6. Ten hostile objections, with rebuttals

1. **"Rendered text isn't vision, and it's one model family."**
   Concede the scope. Claims are per model on rendered-text vs typed-text source following (AGENTS.md; prereg §3.1). Lee et al. treat text-as-image as a modality form of its own. Ghosh used the same family and stimuli.
2. **"Prefix-forcing is off-policy, so it shows nothing about natural reasoning"** (Thought Branches; Wang).
   The estimand is a CDE at fixed instruction, order and wording. Edits are minimal (Jaccard ≥ 0.85, mean 0.95), and replay noise is 0.4% / 1.1% attributable flips. Flipped verdicts *are* more surprising (`verdict_nll` 1.08 vs 0.75 on the 3B; 1.07 vs 0.67 on the 7B), yet the effect persists in the top resistance tertile.
3. **"Binding is just instruction compliance."**
   Agreed, and the prereg says so in advance (§2.3). That's why the faithfulness reading is T3 non-binding: +35.5 / +31.7 pp with no instruction to follow the verdict.
4. **"Dual-competency selection biases the estimate"** (CoTsel).
   The filter is pre-treatment, on separate single-source arms, not on treated outcomes. The estimand is explicitly conditional, pass rates are reported (51.1% / 75.6%), and only the intersection (N = 153) is compared across models.
5. **"The 7B `text_first` +20 pp shows the effect is fragile."**
   It has the same sign, is reported per order as §7.5 requires, and `para_flip − para` in the same order is +51.9. In `text_first` the 7B's own verdict is text for 100% of items, so this cell measures resistance to being pushed toward the image under primacy.
6. **"Forking paths: D1, D2, D3 and §8 were all chosen after dev."**
   All were fixed before the tag and logged in §11, on a disjoint confirm split. Confirm replicated dev within about 0–4 pp on the headline contrasts (Gemini's table, consistent with spot checks here). All three parsers are reported.
7. **"The non-binding wording floor fails."**
   The floor gates only H₀ readings (§2.3 rows 4–5; line 555). The churn (9.3% / 5.3%) is far below the effect, and the signed mean is +2.3 / +0.4 pp. Gemini reports that excluding the churning items leaves H₁ unchanged.
8. **"ChartQA failed, so the reliability question is unanswered."**
   Concede it. The thesis claims source following, and the stopping rule worked as pre-registered (§5).
9. **"Greedy decoding, one rollout."**
   It's a deterministic T = 0 CDE with one fixed batch size per model and replay checks. Sampling robustness is future work.
10. **"This isn't novel next to 2610.20805, 2610.30953 and 2607.27304."**
    §1.1 claims only the combination: the model's own *reliability* verdict, a VLM under image–text conflict, counterbalanced order, a matched-template control, and a binding arm. Every ingredient is credited to prior work.

---

## 7. Next-phase plan

**Phase: manuscript drafting.** Additional GPU runs would be scope creep and a p-hacking risk. The confirmatory question is answered.

**Read-only post-hoc diagnostics.** Run these as one script, labelled exploratory, writing to a *new* folder (not `results_v5_confirm/`):
1. A verdict × order × `own_source` table, binding and non-binding. This is the confound table; the numbers are in §3.
2. A donor order-effect table (primacy), placed next to 2609.26986.
3. A hand-coded audit of 60 7B `text_first` flips, tagging topic anchoring and justification. The regex used here is too crude for a thesis table.
4. The `Neither` partition plus the three-parser table.
5. A `none`-regeneration table (the numbers are in §3).
6. A ChartQA gate taxonomy from `gates.json`, plus 20 hand-read donors.
7. `dl_with_eot` sensitivity (already computed; just tabulate it).

**Figures and tables.** Sources: TP = `v5confirm_conflict_tp_*.jsonl`, MD = `analysis_confirm/analysis_v5.md` / `.json`.

| Item | Content | Source |
|---|---|---|
| Fig 1 | Design schematic (cells, orders, prefills) | `harness_v5.build_content`, `transplant_v5.build_cells` |
| Fig 2 | Forest plot: T2, T2_pair, T3, T1 ± CIs, ε band | MD |
| Fig 3 | Order × direction × verdict | TP (post-hoc 1) |
| Fig 4 | Donor primacy | `v5confirm_conflict_donor_*.jsonl` |
| Fig 5 | `Δℓ` vs behaviour (sign agreement vs baseline; `none` decomposition) | MD + TP |
| Fig 6 | ChartQA attrition funnel | `v5confirm_chartqa_tp_*.gates.json` |
| T1 | Attrition and gates | `v5confirm_conflict_tp_*.gates.json` |
| T2 | Primary readings and Holm p | MD |
| T3 | Parsers and `Neither` | MD + TP |
| T4 | Wording floors and replay noise | MD |
| T5 | Secondary: `Δℓ`, `dl_with_eot`, tertiles, N = 153, lme4 | MD, `lme4_out.txt` |
| T6 | Human coding | `coding_v5/evaluation_v5.json`, `adjudication_v5.csv` |
| T7 | Dev vs confirm | `results_v5/analysis_dev/analysis_v5.json` + MD |
| T8 | Provenance | `*.manifest.json`, `gpu_lock_*.json`, `pip_freeze_confirm.txt` |

**Chapter drafting order.** `Thesis/chapters/` is empty.
1. Ch. 4, Methods: everything is frozen.
2. Ch. 5, Confirmatory results.
3. Ch. 6, Diagnostics, ChartQA and order.
4. Ch. 3, Pilot evolution v3 → v4 (follow the narrative guide's "don't hide past experiments").
5. Ch. 2, Related work: built from §3 of this audit.
6. Ch. 7, Limitations: built from §4 and §6.
7. Ch. 1 and the abstract, last.
