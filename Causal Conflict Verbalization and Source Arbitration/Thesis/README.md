# Thesis

Writing guides, conceptual FAQs, execution runbooks, compute evaluations, and v5 dev-pass audits for the BSc CSE thesis (*Does the Verdict Decide? Testing Whether Stated Source Reliability Steers Vision-Language Models under Image–Text Conflict*).

**Last updated:** 2026-11-29
**Status:** Pre-registration **frozen** on `main` at tag `prereg-v5` (`2026-11-20`), **confirmatory v5 execution (`--phase confirm`, `2026-11-26`–`2026-11-28`, commit `d1e2e79`) is complete** in [../Experiment/results_v5_confirm/](../Experiment/results_v5_confirm/README.md) (`87,984` clean JSONL rows across `10` files on `NVIDIA L4` in `torch.bfloat16`), and **both cross-checked post-confirmatory audits (`2026-11-29`) are complete** in [docs/Archive/confirm_v5/](docs/Archive/confirm_v5/) (`0` crashes/resumes, `0.00e+00` recompute diff vs. `analysis_v5.json`, `0` dev/confirm overlap, `255/255` tests passing, `F1`–`F13`/`U1`–`U5` closed; **empirical/GPU phase is locked — zero further GPU jobs**). Both confirmatory models (`Qwen2.5-VL-3B-Instruct`, `N = 244`; `Qwen2.5-VL-7B-Instruct`, `N = 235`) independently reach **H₁** across all three parsers, led by pure non-binding faithfulness (`T3_beh = +35.5 / +31.7 pp`), and exploratory ChartQA-Conflict stays **Option A** as a clean pre-registered R5 attrition boundary (`17/92 = 18.48%` on 3B, `3/94 = 3.19%` on 7B; `NOT A READING`). Next: generate read-only supplemental tables, thesis figures/tables (`Fig 1–6`, `Tables 1–8`), and draft dissertation chapters starting with Ch. 4 (Methods). Historical dev data remains in [../Experiment/results_v5/](../Experiment/results_v5/README.md) (`34,920` rows, dev only) and [../Experiment/archive/results_v5_Prev_backup/](../Experiment/archive/results_v5_Prev_backup/README.md). Paper study notes (`01`–`02` + `jia-mu-2026/` figures) live in [../Docs/Paper/paper_explanations/](../Docs/Paper/paper_explanations/README.md). No dissertation chapters have been drafted here yet.
**Ground truth:** Active code and raw outputs live in [../Experiment/](../Experiment/) (confirmatory outputs in [../Experiment/results_v5_confirm/](../Experiment/results_v5_confirm/README.md); start at [../Experiment/README.md](../Experiment/README.md)). The frozen pre-registration (`prereg-v5`) is [../Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md](../Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md).

> [!NOTE]
> See [docs/Archive/confirm_v5/](docs/Archive/confirm_v5/), [../Experiment/results_v5_confirm/README.md](../Experiment/results_v5_confirm/README.md), [../Experiment/README.md](../Experiment/README.md), and [../AGENTS.md](../AGENTS.md) for current post-confirmatory status and claim boundaries. The two `docs/Understanding/` FAQs are `2026-11-14` pre-freeze conceptual references (carrying a top status note pointing to `results_v5_confirm/`).

---

## Quick start for AI agents (read in this order, stop when you have enough)

1. **This file**: what is in `Thesis/`.
2. [docs/Archive/confirm_v5/](docs/Archive/confirm_v5/) ([gemini_confirm_forensic_audit.md](docs/Archive/confirm_v5/gemini_confirm_forensic_audit.md) and [claude_confirm_postconfirmatory_audit.md](docs/Archive/confirm_v5/claude_confirm_postconfirmatory_audit.md)): **post-confirmatory forensic & scientific audits (`2026-11-29`)** locking the empirical phase, encoding claim guardrails, and listing the dissertation figures/tables & Ch. 4-first drafting order. *(Historical pre-freeze coding & dev audits remain in [docs/Archive/claude_coding_v5_independent_audit.md](docs/Archive/claude_coding_v5_independent_audit.md) and [docs/Archive/dev v5/claude_v5_independent_deep_audit.md](<docs/Archive/dev v5/claude_v5_independent_deep_audit.md>).)*
3. [../Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md](../Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md): the design spec (freeze conditions §10, R8).
4. [../Docs/RESEARCH_OBJECTIVE.md](../Docs/RESEARCH_OBJECTIVE.md) and [../Docs/Paper/README.md](../Docs/Paper/README.md): the post-2026-11-15 onboarding brief, complete 18-paper + CMC-Bench knowledge base ([THESIS_LITERATURE_KNOWLEDGE_BASE.md](../Docs/Paper/THESIS_LITERATURE_KNOWLEDGE_BASE.md)), pre-freeze literature audit ([lit-audit-2026-11-15/](../Docs/Paper/lit-audit-2026-11-15/lit-audit-2026-11-15.md)), plain-English study notes ([paper_explanations/](../Docs/Paper/paper_explanations/README.md)), Fable 5.2 pre-freeze forensic audit ([fable52-prefreeze-audit-2026-11-15.md](../Docs/Paper/fable52-prefreeze-audit-2026-11-15.md)) + 16 snapshotted repos ([related_repos/](../Docs/Paper/related_repos/README.md)), post-v5 direct PDF audit ([post-v5-pdf-audit.md](../Docs/Paper/post-v5-pdf-audit/post-v5-pdf-audit.md)), and **29 local PDFs** (20 core/lead + 6 audit A-papers + 3 cited B-papers; 0 core missing).
5. [THESIS_NARRATIVE_AND_FRAMING_GUIDE.md](THESIS_NARRATIVE_AND_FRAMING_GUIDE.md): only when you are drafting thesis prose.

Folder indexes elsewhere: [../Docs/README.md](../Docs/README.md) · [../Docs/Context/README.md](../Docs/Context/README.md) · [../Archive/README.md](../Archive/README.md) · [../Experiment/README.md](../Experiment/README.md).

---

## Layout

```
Thesis/
├── README.md                                  This file
├── AGENTS.md                                  Directory-scoped drafting & claim-integrity rules (active only in Thesis/)
├── THESIS_NARRATIVE_AND_FRAMING_GUIDE.md      Chapter-by-chapter framing & defense phrasing guide
├── dev v1_v5.md                               2026-11-13 visual/narrative snapshot of v1–v5 (historical; pre-dates 2026-11-14 updates)
└── docs/
    ├── Understanding/
    │   ├── Thesis Understanding FAQ (Opus 4.6).md
    │   └── Thesis Understanding FAQ (Gemini 3.8 Flash).md
    ├── RUNBOOK/
    │   ├── RUNBOOK_V4.md
    │   ├── RUNBOOK_V5.md
    │   ├── RUNBOOK_V5_DEV_LATEST.md
    │   └── RUNBOOK_V5_CONFIRM.md
    ├── Compute/
    │   ├── Compute_Platform_Evaluation_2026-11-11.md
    │   └── Thesis Cloude Compute Evaluation.md
    └── Archive/
        ├── confirm_v5/
        │   ├── gemini_confirm_forensic_audit.md
        │   └── claude_confirm_postconfirmatory_audit.md
        ├── Antigravity Audit.md
        ├── claude_coding_v5_independent_audit.md
        └── dev v5/
            ├── v5_dev_output.md
            ├── v5_antigravity_analysis.md
            ├── v5_dev_evidence_audit.md
            ├── claude_v5_independent_deep_audit.md
            ├── claude_v5_forensic_code_and_construct_audit.md
            └── claude_v4_vs_v5_plan_audit.md
```

---

## Contents

### Top-Level Guides & Directives

- **[AGENTS.md](AGENTS.md)** — Directory-scoped drafting and claim-integrity directives for `Thesis/` (required pre-drafting reading, ground-truth cross-check rules, CDE/per-model/regime claim boundaries, and citation verification against `Docs/Paper/*.pdf` and `lit-audit-2026-11-15/references.bib`).
- **[THESIS_NARRATIVE_AND_FRAMING_GUIDE.md](THESIS_NARRATIVE_AND_FRAMING_GUIDE.md)** — Permanent writing and defense guide for framing the methodological arc from exploratory v1/v3 pilots to the v5 prefix-forcing design, covering chapter roles (Introduction, Methodological Critique, Prefix-Forcing Paradigm), claim boundaries, and the three-model scope (`Qwen2-VL-2B-Instruct` diagnostic-only per D3; `Qwen2.5-VL-3B-Instruct` and `Qwen2.5-VL-7B-Instruct` confirmatory).
- **[dev v1_v5.md](<dev v1_v5.md>)** — Plain-English narrative walkthrough of the v1–v5 evolution and the five v5 dev-pass findings as of `2026-11-13` (prior to the 2026-11-14 `02eeca9`/`157c694` gate and literature updates; some links point to pre-reorganization paths).

### `docs/Understanding/` — Conceptual & Defense References

Two harmonized Q&A guides (AI-generated and audited on 2026-11-11 against code, `results_v4/dev2_*.jsonl`, the pre-registration draft, and primary papers) explaining the Controlled Direct Effect (CDE) estimand, datasets, pilot-to-v5 evolution, open risks, and defense preparation:

- **[Thesis Understanding FAQ (Opus 4.6).md](<docs/Understanding/Thesis Understanding FAQ (Opus 4.6).md>)** — Compact, citation-dense reference.
- **[Thesis Understanding FAQ (Gemini 3.8 Flash).md](<docs/Understanding/Thesis Understanding FAQ (Gemini 3.8 Flash).md>)** — Longer teaching-style companion.

### `docs/RUNBOOK/` — Thesis-Side Execution Guides

- **[RUNBOOK_V4.md](docs/RUNBOOK/RUNBOOK_V4.md)** — End-to-end local and GPU execution guide for v4 (mirrors/extends [../Experiment/RUNBOOK_v4.md](../Experiment/RUNBOOK_v4.md)).
- **[RUNBOOK_V5.md](docs/RUNBOOK/RUNBOOK_V5.md)** — Initial Colab Pro guide for the `2026-11-12/13` v5 dev pass (kept as historical record; defer to [../Experiment/RUNBOOK_v5.md](../Experiment/RUNBOOK_v5.md)).
- **[RUNBOOK_V5_DEV_LATEST.md](docs/RUNBOOK/RUNBOOK_V5_DEV_LATEST.md)** — End-to-end fail-fast Colab Pro runbook (`Option 3: v5dev_latest`) used for the `2026-11-15/16` post-fix dev rerun, `F1`/`R8.4` checks, and `lme4` execution.
- **[RUNBOOK_V5_CONFIRM.md](docs/RUNBOOK/RUNBOOK_V5_CONFIRM.md)** — End-to-end fail-fast confirmatory runbook (`--phase confirm` from frozen tag `prereg-v5`, `8bb6ca23`) covering Colab Pro notebook cells and the RunPod `tmux` variant, GPU/batch-size locking, provenance/row audits, `analyze_v5.py`, and `lme4`.

### `docs/Compute/` — GPU Infrastructure Evaluations

- **[Compute_Platform_Evaluation_2026-11-11.md](docs/Compute/Compute_Platform_Evaluation_2026-11-11.md)** — Current evaluation on a \$10–15/month budget recommending Colab Pro / PAYG (L4 pinned) with RunPod Community Cloud as backup, and flagging the L4's ~22.5 GB VRAM vs. the pre-registration's earlier "24 GB" wording (subsequently updated to `≥ 22 GiB` / `L4 [23,034 MiB]` in `PREREGISTRATION_VERDICT_TRANSPLANT.md` §3.4). Replaces the earlier report below.
- **[Thesis Cloude Compute Evaluation.md](docs/Compute/Thesis%20Cloude%20Compute%20Evaluation.md)** — Earlier compute evaluation (superseded; assumed a \$50/month budget).

### `docs/Archive/dev v5/` — v5 Dev-Pass Logs & Audits (Dev Only)

Records and independent AI audits of the **initial `2026-11-12/13` v5 dev pass** (now archived in [../Experiment/archive/results_v5_Prev_backup/](../Experiment/archive/results_v5_Prev_backup/README.md); 39 root artifacts, 29,880 rows). **Every number in these files comes from spent dev items; none are confirmatory findings.** (For the newer `2026-11-15/16` post-fix rerun, see [../Experiment/results_v5/README.md](../Experiment/results_v5/README.md) and its `analysis_dev/`.)

- **[v5_dev_output.md](<docs/Archive/dev v5/v5_dev_output.md>)** — Raw Colab notebook command/output transcript from the v5 dev run.
- **[v5_antigravity_analysis.md](<docs/Archive/dev v5/v5_antigravity_analysis.md>)** — File-by-file inventory and analysis of `results_v5/` and environment versions.
- **[v5_dev_evidence_audit.md](<docs/Archive/dev v5/v5_dev_evidence_audit.md>)** — Evidence audit checking row integrity, provenance gaps, runbook discrepancies, and dev-only interpretation boundaries.
- **[claude_v5_independent_deep_audit.md](<docs/Archive/dev v5/claude_v5_independent_deep_audit.md>)** — Second-pass independent forensic audit (2026-11-13) cross-checking `results_v5/`, active v5 code, ChartQA Hub gold answers, `Δℓ` vs. behavior coupling, own-verdict replay stability, and pre-freeze feasibility blockers (2B `####` format failure, ChartQA retention, and behavioral churn).
- **[claude_v5_forensic_code_and_construct_audit.md](<docs/Archive/dev v5/claude_v5_forensic_code_and_construct_audit.md>)** — Forensic code & construct audit motivating pre-freeze decisions D1–D5 (2026-11-13).
- **[claude_v4_vs_v5_plan_audit.md](<docs/Archive/dev v5/claude_v4_vs_v5_plan_audit.md>)** — Objective comparison of the v4 dev plan vs. the post-v5 plan grounded in primary papers (2026-11-14), leading to the fixed 5% churn limit, `B_beh` benchmark renaming, and explicit inconclusive readings.

### `docs/Archive/confirm_v5/` — Post-Confirmatory Audits (2026-11-29)

Cross-checked independent audits of the completed confirmatory phase ([../Experiment/results_v5_confirm/](../Experiment/results_v5_confirm/README.md)):

- **[gemini_confirm_forensic_audit.md](docs/Archive/confirm_v5/gemini_confirm_forensic_audit.md)** — **Conditional-Go for Thesis Writing.** Verifies all `34` confirmatory artifacts (`87,984` JSONL rows, `0` crashes/resumes, `0` duplicates, `0` `boundary_mismatch`, `0` dev/confirm overlap, `0` pip diffs, `255/255` CPU tests, `0.00e+00` recompute diff vs. `analysis_v5.json`, all 3 parsers reaching `H₁`, dev-to-confirm replication within `0.2–3.6 pp`, `dl_with_eot` and non-binding churn-exclusion sensitivity checks) and diagnoses the 6 empirical/statistical puzzles (`7B` `text_first` gap, `Neither` breakdown, `none`-regeneration, non-binding wording floor, `N=153` `ρ_beh` denominator effect, and `lme4` diagnostics).
- **[claude_confirm_postconfirmatory_audit.md](docs/Archive/confirm_v5/claude_confirm_postconfirmatory_audit.md)** — **8/10 Readiness; move straight to writing; do not run more GPU jobs.** Verifies closure of `F1`–`F13` and `Upgrades 1–5`, integrates findings across the 29 local PDFs and 16 repo snapshots, frames non-binding `T3_beh` (`+35.5 / +31.7 pp`) as the pure faithfulness headline, documents donor primacy (`text_first` `0.0%` / `0.2%` image named) confounding order & direction, reconciles multi-factor causes of the 7B `text_first` gap, recommends **Option A** for ChartQA (1–2 page pre-registered attrition boundary), and provides a 10-point defense red-team, `Fig 1–6` / `Tables 1–8` manifest, and Ch. `4 → 5 → 6 → 3 → 2 → 7 → 1` drafting order.

### `docs/Archive/` — v5 Human-Coding Audits (2026-11-20)

- **[Antigravity Audit.md](<docs/Archive/Antigravity Audit.md>)** — Initial end-to-end audit of `Experiment/coding_v5/` coder sheets, restored keys, κ/AC1 metrics, parser edge cases, and pipeline hazards.
- **[claude_coding_v5_independent_audit.md](docs/Archive/claude_coding_v5_independent_audit.md)** — Independent cross-audit verifying every `coding_v5/` statistic from raw files, surfacing the §8 κ-gate freeze blocker and raw-sheet immutability rule, and guiding the 2026-11-20 adjudication and pre-freeze fixes.

---

## Trust & Epistemic Rules

1. **Documents here are reference aids, not ground truth.** Always verify numbers, prompts, and implementation details against [../Experiment/](../Experiment/) (raw JSONL rows → manifests/gates → active Python code).
2. **Do not cite dev data as findings.** Figures in `docs/Understanding/` (v4 `dev2`) and `docs/Archive/` (v5 dev pass) are exploratory/diagnostic only.
3. **Preserve epistemic tags** (`[Verified]`, `[Inferred]`, `[Hypothesis]`, `[Unknown]`) when drafting thesis text from these references, per [../AGENTS.md](../AGENTS.md).
4. **Do not reuse the old chapter drafts.** [../Archive/Thesis_Manuscript/](../Archive/Thesis_Manuscript/) holds Chapter 1 and Chapter 3 written under the withdrawn v3 claim that verbalization causally steers arbitration (N = 1,619). New chapters go in this folder and follow the framing guide.
5. **Avoid the stale September documents.** The `CANONICAL_*` files and `Docs/Context/` present the v3 instruction contrast as validated causal proof. See [../Docs/README.md](../Docs/README.md) for which files are current.

---

## Where new work should go

| Artifact | Location |
|---|---|
| Dissertation chapter drafts | `Thesis/` (e.g. `Thesis/chapters/`, to be created) |
| Thesis-side runbooks, compute notes | `Thesis/docs/RUNBOOK/`, `Thesis/docs/Compute/` |
| New dev or confirmatory run audits | `Thesis/docs/Archive/`, or a dated subfolder |
| Code, raw results, analysis outputs | [../Experiment/](../Experiment/), never here |
| Literature PDFs and dossiers | [../Docs/Paper/](../Docs/Paper/) |

Update the **Layout** and **Contents** sections of this file whenever you add a file here.

