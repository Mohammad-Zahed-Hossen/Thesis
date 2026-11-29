# Thesis/AGENTS.md — Scoped Directives for Thesis Drafting & Defense Prose

> Applies only when working inside `Thesis/`. Zero token cost when coding in `Experiment/`.

## 1. Required Context Before Drafting Chapters
1. Read `Thesis/THESIS_NARRATIVE_AND_FRAMING_GUIDE.md` for chapter narrative structure and approved vs. forbidden phrasing.
2. Read `Docs/RESEARCH_OBJECTIVE.md` and `Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md` (§1–§2, §10–§11) for exact hypotheses, estimands, and claim boundaries.
3. Ground all citations in `Docs/Paper/THESIS_LITERATURE_KNOWLEDGE_BASE.md` (`18` core + CMC-Bench), `Docs/Paper/lit-audit-2026-11-15/lit-audit-2026-11-15.md` (`1,452` screened records; `references.bib` with `47` entries), and local PDFs in `Docs/Paper/`.
4. Read [Experiment/results_v5_confirm/README.md](../Experiment/results_v5_confirm/README.md) and both cross-checked post-confirmatory audits (`Thesis/docs/Archive/confirm_v5/claude_confirm_postconfirmatory_audit.md` and `gemini_confirm_forensic_audit.md`) for verified confirmatory statistics, empirical-phase lock status, claim-boundary guardrails, and defense rebuttals. Drafting order: `Ch. 4 → 5 → 6 → 3 → 2 → 7 → 1`.

## 2. Ground-Truth & Numeric Integrity Rules
- **Verify every number from ground truth:** Cross-check counts, CIs, $p$-values, and model metrics against `Experiment/results_v5_confirm/` (confirmatory Math ground truth + `analysis_confirm/`), `Experiment/results_v5/` (dev only), `Experiment/coding_v5/evaluation_v5.json`, `Experiment/coding_v5/adjudication_v5.csv`, `*.manifest.json` / `*.gates.json`, and `Experiment/*.py`. Never copy numbers blindly from narrative `.md` files.
- **Dev vs. confirmatory boundary:** Never present v3 pilot (`results_v3/`), v4 dev (`results_v4/`), or v5 dev (`results_v5/v5dev_*`) numbers as confirmatory findings. Label them explicitly as exploratory/dev-tuning only.
- **Do not cite deprecated material:** Never cite `Docs/Paper/Archive/` papers or superseded v3 reports (`results_v3/statistical_report v3.0.md`, `thesis_contingency_table v3.0.tex`).

## 3. Mandatory Framing & Claim Boundaries
- **Estimand:** Prefix-forcing identifies a **Controlled Direct Effect (CDE)** at fixed instruction, order, and wording—never call it mediation or a natural indirect effect.
- **Regime & model scope:** Confirmatory claims apply **per model** (`Qwen2.5-VL-3B-Instruct` `N = 244`, `Qwen2.5-VL-7B-Instruct` `N = 235`) in Math (GSM8K/SVAMP) at `k = 1`, greedy decoding, and cover *rendered-text image vs. typed-text source following* (not reliability judgement or general natural visual evidence). **Empirical/GPU phase is locked — do not run more GPU jobs.** `ChartQA-Conflict` stays **Option A** as a clean pre-registered R5 gate-attrition finding (`17/92`, `3/94`; `NOT A READING`, no post-hoc GPU rerun); `Qwen2-VL-2B-Instruct` is diagnostic-only (D3). `3B vs. 7B` (`N = 153`) is a descriptive within-generation size comparison whose co-primary contrasts disagree in sign (`−9.5 pp` vs. `+5.6 pp`), never an inverse-scaling claim.
- **Faithfulness headline & structural confounds:** Lead faithfulness claims with **non-binding `T3_beh` (`+35.5 / +31.7 pp`)** and explicitly qualify binding (`+51.2 / +43.6 pp`) as close to a manipulation check (prereg §2.3). State that free donor **primacy** (`text_first` `100%` `own_source = text`) confounds order and direction, do not attribute the 7B `text_first` `flip − own` vs. `para_flip − para` gap to a single mechanism (order resistance, topic anchoring, and `F9` justification stripping all contribute), and report `Δℓ`'s poor answer tracking (`52.4% / 56.2%`) as a methodological validation of pre-freeze D1.
- **Equivalence & H₀ caveat:** Report `Inconclusive` whenever neither decision-relevant nor TOST-equivalent (`ε = 5.0 pp`). Any H₀ reading must explicitly state the off-preference **prefill-resistance** caveat (`arXiv:2606.12747`) alongside `verdict_nll` stratification.
- **Citation accuracy:** Verify exact author names, titles, arXiv IDs/DOIs, venues, and table/page numbers against `Docs/Paper/*.pdf` or `lit-audit-2026-11-15/references.bib` before including any citation or BibTeX entry.
