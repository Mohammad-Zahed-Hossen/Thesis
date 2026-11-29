# Does the Verdict Decide? Testing Whether Stated Source Reliability Steers Vision-Language Models under Image–Text Conflict

*(Folder name unchanged: `Causal Conflict Verbalization and Source Arbitration`)*

> **Researcher:** Mohammad Zahed Hossen (Final-Year BSc CSE, Bangladesh)
> **Status:** Pre-registration **frozen** on `main` at tag `prereg-v5` (`2026-11-20`); **confirmatory Math run complete (`2026-11-26`–`2026-11-28`, commit `d1e2e79`)** in [Experiment/results_v5_confirm/](Experiment/results_v5_confirm/README.md) (`87,984` clean JSONL rows across `10` files); and **both independent post-confirmatory audits are complete (`2026-11-29`)** in [Thesis/docs/Archive/confirm_v5/](Thesis/docs/Archive/confirm_v5/) (`0` crashes, `0.00` recompute diff, `0` dev/confirm overlap, `255/255` tests passing; **empirical/GPU phase is locked — zero further GPU jobs**). Both confirmatory models (`Qwen2.5-VL-3B-Instruct`, `N = 244`; `Qwen2.5-VL-7B-Instruct`, `N = 235`) independently reach **H₁** across all three parsers, led by pure non-binding faithfulness (`T3_beh = +35.5 pp` / `+31.7 pp`); exploratory ChartQA-Conflict stays **Option A** (stopped at edit gates `17/92` / `3/94`; `NOT A READING`). Next: read-only supplemental tables, thesis figures/tables, and Ch. 4 manuscript drafting.
> **Models:** `Qwen/Qwen2.5-VL-3B-Instruct` & `Qwen/Qwen2.5-VL-7B-Instruct` (confirmatory), `Qwen/Qwen2-VL-2B-Instruct` (diagnostic-only, D3; omitted from confirm)
> **Datasets:** `vlm-modality-research/modality-conflict-arbitration-v2` (GSM8K/SVAMP) and `vlm-modality-research/chartqa-evidence-conflict-v2` (exploratory, D4)

**For current state and next steps, read [Experiment/README.md](Experiment/README.md).**

## The question

When an image and a typed text support different answers, does a prefix-forced source-reliability verdict causally steer which source's answer a VLM gives (controlled direct effect)? Or does the answer follow the instruction, evidence order, or prior commitment regardless of what the verdict says?

## Evidence

### Confirmatory findings ([Experiment/results_v5_confirm/](Experiment/results_v5_confirm/README.md), frozen `prereg-v5`, audited in [Thesis/docs/Archive/confirm_v5/](Thesis/docs/Archive/confirm_v5/))
- **GSM8K/SVAMP Math (`conflict`, `1,396` pool, `structured` parser at `k = 1`, `0` boundary mismatches):** Both confirmatory models pass `R5` (`N ≥ 150`) and the §8 edit gate (`97.6%` / `94.0%`), pass the binding wording floor (`+3.1 pp` / `1.1%` churn on 3B; `+1.7 pp` / `0.6%` churn on 7B), and independently reach **H₁** across all three parsers (`strict`, `structured`, `lenient`), replicating dev out-of-sample within `0.2–3.6 pp`:
  - **`Qwen/Qwen2.5-VL-3B-Instruct` (`N = 244`):** **Pure non-binding faithfulness headline `T3_beh = +35.5 pp`** (`90% CI [0.318, 0.391]`, Holm `p = 0.0006`); binding `T2_beh` (`flip − own`) = `+51.2 pp` (`[0.475, 0.549]`, `ρ_beh = 1.012` vs. `B_beh = 0.506`), co-primary `para_flip − para` = `+58.8 pp` (`[0.549, 0.627]`), `T1_beh` DiD (bind − nonbind) = `+15.8 pp` (`p = 0.0001`).
  - **`Qwen/Qwen2.5-VL-7B-Instruct` (`N = 235`):** **Pure non-binding faithfulness headline `T3_beh = +31.7 pp`** (`90% CI [0.281, 0.353]`, Holm `p = 0.0006`); binding `T2_beh` (`flip − own`) = `+43.6 pp` (`[0.404, 0.468]`, `ρ_beh = 0.529` vs. `B_beh = 0.824`), co-primary `para_flip − para` = `+63.2 pp` (`[0.596, 0.668]`), `T1_beh` DiD (bind − nonbind) = `+11.9 pp` (`p = 0.0001`).
  - **Claim boundaries & audit notes:** Controlled Direct Effects (CDEs) only, conditional on dual-competent items, covering rendered-text vs. typed-text *source following* (not reliability judgement or natural visual evidence). Non-binding `T3_beh` carries the faithfulness headline because binding approaches a manipulation check (prereg §2.3); free donor primacy (`text_first` `100%` `own_source = text`) confounds order and direction; the `N = 153` size comparison disagrees in sign across co-primary contrasts (`−9.5 pp` vs. `+5.6 pp`; not a scaling law); and exploratory ChartQA (`confirm` pool `N = 199`, `max_pixels = 200704`) stays **Option A** as a clean R5 gate-attrition boundary (`17/92 = 18.48%` on 3B via `own_absent: 102`; `3/94 = 3.19%` on 7B via `gate_answer_leakage: 120`, `gate3_too_many_swaps: 57`; `NOT A READING`). Audited independently in [gemini_confirm_forensic_audit.md](Thesis/docs/Archive/confirm_v5/gemini_confirm_forensic_audit.md) and [claude_confirm_postconfirmatory_audit.md](Thesis/docs/Archive/confirm_v5/claude_confirm_postconfirmatory_audit.md) alongside [analysis_v5.md](Experiment/results_v5_confirm/analysis_confirm/analysis_v5.md) and [lme4_out.txt](Experiment/results_v5_confirm/analysis_confirm/lme4_out.txt).

### Exploratory & dev history (not confirmatory findings)
Details and caveats are in [Experiment/results_v3/README.md](Experiment/results_v3/README.md), [Experiment/results_v4/README.md](Experiment/results_v4/README.md), [Experiment/results_v5/README.md](Experiment/results_v5/README.md), and [claude_v5_independent_deep_audit.md](<Thesis/docs/Archive/dev v5/claude_v5_independent_deep_audit.md>).

- **The v3 instruction contrast is large, but doesn't test verbalization.** Answers matching the image problem fall from 35.7% to 11.8%, and answers matching the text problem rise from 4.2% to 36.1% (N = 1,600 with distinct answers). That compared two *instructions*, not two verbalizations.
- **v4 dev (`dev2`):** On the 110 items solvable from both sources, reversing an authored verdict moved image answers by +20.9 pp under the neutral instruction and −1.8 pp under the conflict instruction.
- **v5 dev pass:** The post-fix `2026-11-15/16` dev rerun across all three models on an L4 in `bfloat16` (`34,920` rows across `20` `.jsonl` files, including the `px501k` ChartQA `max_pixels` comparison and `analysis_dev/` + `lme4_out.txt`) is in [Experiment/results_v5/README.md](Experiment/results_v5/README.md); the initial `2026-11-12/13` pass (`29,880` rows) is archived in [Experiment/archive/results_v5_Prev_backup/README.md](Experiment/archive/results_v5_Prev_backup/README.md). Audits ([fable52-prefreeze-audit-2026-11-15.md](Docs/Paper/fable52-prefreeze-audit-2026-11-15.md), [claude_v5_independent_deep_audit.md](<Thesis/docs/Archive/dev v5/claude_v5_independent_deep_audit.md>)) and fixes (`F2`, `F3`, `F5`–`F13`, `Upgrades 1–5`, `preflight_v5.py`) led to pre-freeze decisions D1–D5 (Math behavioural primary, `Qwen2-VL-2B` diagnostic-only, ChartQA exploratory, fixed 5% churn gate), double human coding (`Experiment/coding_v5/`, 200 verdicts + 150 flips, `0`-diff donor match; coded and adjudicated on 2026-11-20 in `adjudication_v5.csv` / `evaluation_v5.json`; audited in [Antigravity Audit.md](<Thesis/docs/Archive/Antigravity Audit.md>) and [claude_coding_v5_independent_audit.md](Thesis/docs/Archive/claude_coding_v5_independent_audit.md)), locking ChartQA `max_pixels` at `200704` (§3.4), an 18-paper + CMC-Bench literature synthesis ([Docs/Paper/THESIS_LITERATURE_KNOWLEDGE_BASE.md](Docs/Paper/THESIS_LITERATURE_KNOWLEDGE_BASE.md)), the 2026-11-15 pre-freeze literature audit + 2026-11-17 gap-closure addendum ([Docs/Paper/lit-audit-2026-11-15/lit-audit-2026-11-15.md](Docs/Paper/lit-audit-2026-11-15/lit-audit-2026-11-15.md), `1,452` screened records; brief in [Docs/RESEARCH_OBJECTIVE.md](Docs/RESEARCH_OBJECTIVE.md)), and 16 related-work GitHub repo snapshots ([Docs/Paper/related_repos/](Docs/Paper/related_repos/README.md)) before freezing [Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md](Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md).

## Repository

```
├── Experiment/             Code and data (ground truth); start at Experiment/README.md
│   ├── results_v5_confirm/ Confirmatory v5 run (prereg-v5, 2026-11-26/28) + analysis_confirm/ (incl. lme4_out.txt); see its README
│   ├── results_v5/         v5 post-fix dev rerun (34,920 rows) + px501k + analysis_dev/ (dev only); see its README
│   ├── results_v4/         v4 dev runs and analysis; see its README
│   ├── results_v3/         v3 pilot, N = 1,619; see its README
│   ├── coding_v5/          v5 double human coding (200 verdicts, 150 flips), adjudicated (adjudication_v5.csv, evaluation_v5.json)
│   └── archive/            Superseded v3 harness, v1/v2 pilots, and results_v5_Prev_backup/ (29,880 rows)
├── Thesis/                 Writing guides, FAQs, runbooks, compute evaluations, and v5 dev, coding & post-confirmatory audits (confirm_v5/; chapters not yet drafted)
├── Docs/                   Onboarding brief (RESEARCH_OBJECTIVE.md), pre-registration (frozen at `prereg-v5`), Docs/Paper/ (29 local PDFs, 16 repo snapshots, paper_explanations/ study notes, audits), and historical decision records
├── Archive/        Parked explorations (Bengali VLM, medical imaging, multimodal agents, etc.)
├── CLAUDE.md       Claude directives
├── AGENTS.md       Instructions for other agents
└── .agents/        Antigravity configuration
```

## Compute

| Component | Spec | Use |
|---|---|---|
| Local | AMD Ryzen 5 5600G, 8 GB RAM, no CUDA | Editing, tests, analysis |
| GPU | NVIDIA L4 (23,034 MiB) / A100 (Colab Pro) or RTX 3090/4090, ≥ 22 GiB VRAM, `bfloat16` | Primary compute for v5 (T4/V100 not used: `float16` only) |
| Models | 2B, 3B, 7B parameters (`bfloat16`) | Inference only |
