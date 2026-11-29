# Docs/Paper — Primary Sources & Literature Audits

Downloaded primary papers (**29 local PDFs**: 19 core sources + 1 Ch. 2 lead + 6 A-graded papers + 3 cited B-graded methodology papers from the 2026-11-15 audit; 0 missing core PDFs) and audited literature syntheses grounding the pre-registration [../PREREGISTRATION_VERDICT_TRANSPLANT.md](../PREREGISTRATION_VERDICT_TRANSPLANT.md).

**Trust level:** PDFs are **primary sources** (highest trust for literature claims). All `.md` reports here are AI-prepared from primary PDFs and AlphaXiv reads; always verify any verbatim quote against the PDF before putting it in the dissertation.
**Moved:** This folder was `Archive/Paper/` until commit `7fd3219`. Older files (`Docs/Decision_Audits/Idea.md`, the 2026-11-10 dossier) may still say `Archive/Paper/…` — read that as `Docs/Paper/…`.

> **Token tip for agents:** Don't open raw PDFs (0.7–23 MB each) unless verifying a specific quote. Start at [THESIS_LITERATURE_KNOWLEDGE_BASE.md](THESIS_LITERATURE_KNOWLEDGE_BASE.md) for all 18 core papers + CMC-Bench + Ch. 2 leads, and [post-v5-pdf-audit.md](post-v5-pdf-audit/post-v5-pdf-audit.md) for cropped table PNGs and #15–#19 / Ch. 2 lead autopsies.

---

## Layout

```
Docs/Paper/
├── README.md                              This file
├── THESIS_LITERATURE_KNOWLEDGE_BASE.md    ★ Complete 18-paper + CMC-Bench dossier (start here)
├── post-v5-pdf-audit/                     Direct PDF audit of #15–#19 + Ch. 2 leads (2026-11-14) + 10 PNG crops
├── lit-dossier-verdict-transplant/        Original 10+4 dossier (2026-11-10) + 4 PNG figure crops
├── prereg-freeze-audit/                   Pre-registration freeze audit (2026-11-10) + 3 PNG figure crops
├── lit-audit-2026-11-15/                  Pre-freeze exhaustive literature audit: report, papers.csv, search_log.csv, references.bib
├── fable52-prefreeze-audit-2026-11-15.md    Fable 5.2 pre-freeze forensic audit (commit `03274b3`, F1–F13 + Upgrades 1–5)
├── fable52_audit_scripts/                 5 helper forensic scripts preserved from Fable 5.2 audit
├── related_repos/                         Source-only commit-pinned snapshots of 16 related-work GitHub repos (+ 3 read-only comparisons)
├── paper_explanations/                    Plain-English reading notes (`01`–`02`, `jia-mu-2026/` figures, `README.md`)
├── <29 local arXiv / Anthology PDFs>      19 core sources + 2606.22862.pdf (see §1) + 6 audit A + 3 audit B papers (see §1b–§1c)
└── Archive/                               Old-topic papers and peer theses — NOT cited by v5
```

---

## Audit & Knowledge Documents

| File | Date | What it is | Key sections |
|---|---|---|---|
| [fable52-prefreeze-audit-2026-11-15.md](fable52-prefreeze-audit-2026-11-15.md) | 2026-11-15 | **Fable 5.2 pre-freeze forensic audit (commit `03274b3`).** Audits code vs. dev pass, provenance, human coding, R8.4 pixel cap, edit gates, wording floor, and 6 related-work GitHub repos (subsequently expanded to 16 snapshots + 3 read-only reviews across 29 PDFs); companion scripts in [fable52_audit_scripts/](fable52_audit_scripts/) and repo snapshots in [related_repos/](related_repos/README.md). | §1 verdict · §2 F1–F13 · §4 repos · §5–7 execution & patch plan |
| [lit-audit-2026-11-15.md](lit-audit-2026-11-15/lit-audit-2026-11-15.md) | 2026-11-15 (+ 2026-11-17 addendum) | **Pre-freeze exhaustive literature audit.** `164` search/lookup rows (alphaXiv, OpenAlex, PubMed + citation snowball); `1,452` unique records screened (`1,260` on 2026-11-15 + `192` on 2026-11-17); `6` A + `41` B papers (`47` BibTeX entries); all §6 gaps closed; novelty verdict *intact, needs narrowing*; proposed §1.1 rewording; KB corrections. Research brief at [../RESEARCH_OBJECTIVE.md](../RESEARCH_OBJECTIVE.md). | §0 summary · §1 threats + §1.1 rewording · §2 A spec sheets · §3 B table · §4 design implications · §5 KB corrections · §6 coverage · §7 2026-11-17 addendum |
| [THESIS_LITERATURE_KNOWLEDGE_BASE.md](THESIS_LITERATURE_KNOWLEDGE_BASE.md) | 2026-11-14 | **Complete 18-paper + CMC-Bench report.** Merges local PDF audits + AlphaXiv Passes 1 & 2 + post-v5 direct PDF verification, fixes cross-pass errors, and reconciles design rules against D1–D5. | §0 PDF inventory · §1 verification fixes · §2 19-source matrix · §3 full spec sheets + Ch. 2 leads · §4 design rules · §5 pre-freeze checklist |
| [post-v5-pdf-audit.md](post-v5-pdf-audit/post-v5-pdf-audit.md) | 2026-11-14 | **Post-v5 direct PDF audit (#15–#19 + 2 Ch. 2 leads).** Verifies downloaded PDFs #15–#19 + `2606.22862`, audits gated NeurIPS 2026 abstract (`uul4iRQSJ2`, `[PDF Not Available]`), resolves TOST/novelty checks, and stores 10 PNG table crops in `figures/`. | §0 integrity table · §1 #15–#19 autopsies · §2 Ch. 2 leads & 3 design Qs · §3 repo sync |
| [lit-dossier-verdict-transplant.md](lit-dossier-verdict-transplant/lit-dossier-verdict-transplant.md) | 2026-11-10 | Initial evidence base (10 core + 4 discovered). Superseded as primary index by the Knowledge Base above, but retains verbatim quotes and 4 PNG crops. | §0 scope & corrections · §1 matrix · §2 mechanistic deep dive · §3 countermeasures · §4 novelty boundary · §5 reviewer objections |
| [prereg-freeze-audit.md](prereg-freeze-audit/prereg-freeze-audit.md) | 2026-11-10 | Freeze-readiness audit of the initial pre-registration draft. Autopsies of `2610.33841`, `2610.19407`, `2609.06704`, `2608.17205`, R1–R8 resolutions, and 3 PNG crops. | §1 paper autopsies · §2 dev data · §4 missing templates · §5 replacement novelty claim |
| [paper_explanations/](paper_explanations/README.md) | 2026-11-29 | **Plain-English researcher study notes** in reading order (`01_lanham_2023_measuring_faithfulness.md` for `2307.13702`, `02_jia_mu_2026_decorative_to_load_bearing.md` for `2609.25366`, plus `jia-mu-2026/` cropped figures), linking papers to `prereg-v5`. | Index · Paper `01` · Paper `02` |

---

## 1. The 20 Primary Sources Locally Present (`Docs/Paper/*.pdf`)

| File | Short name | Why it matters to the thesis | Audit coverage |
|---|---|---|---|
| [2608.17205.pdf](2608.17205.pdf) | *Which Source Wins?* (Ghosh et al., 2026) | **Source of both stimulus sets** (GSM8K/SVAMP + ChartQA-Conflict); `####` margin precedent | Freeze audit §1.4 + AlphaXiv Pass 1 |
| [2610.33841.pdf](2610.33841.pdf) | *Grounding on Request* (Dassen et al., 2026) | Benchmark for explicit-source control arms & directional asymmetry | Freeze audit §1.1 + AlphaXiv Pass 1 |
| [2610.19407.pdf](2610.19407.pdf) | *Biased Bayesian Observers* (Barua et al., 2026) | Length-normalized log-odds margin; 1.4–3.8× text-evidence dominance | Freeze audit §1.2 + AlphaXiv Pass 1 |
| [2609.06704.pdf](2609.06704.pdf) | *Counterfactual Tests for CoT Faithfulness* (Menzat et al., 2026) | Continuous vs. saturating binary scores; no-op control; B=10,000 permutation | Freeze audit §1.3 + AlphaXiv Pass 2 |
| [2609.26986.pdf](2609.26986.pdf) | *Evidence Noncommutativity* (Li et al., 2026) | +15–16.7 pp order effect in Qwen2.5-VL-3B → **counterbalanced order without letters** | Dossier pp. 1–5 + AlphaXiv Pass 1 |
| [2610.38296.pdf](2610.38296.pdf) | *Hidden Commitment* (Assefa & Cho, ICML 2026) | Internal source commitment vs. conflict disclosure (text-only) | Dossier pp. 1–7 + AlphaXiv Pass 1 |
| [2607.27304.pdf](2607.27304.pdf) | *Position, Not Provenance / CoT-Mediate* (Bhowal et al., ICVGIP 2026) | Prefix-forcing > re-prompting; minimal-edit gates; short-horizon paraphrase floor 1.7–3.3% | Dossier pp. 1–6 + AlphaXiv Pass 1 |
| [2604.14888.pdf](2604.14888.pdf) | *Answer Inertia* (Sánchez Villegas et al., COLM 2026) | Early CoT commitment across 18 VLMs incl. Qwen2.5-VL-3B/7B | Dossier pp. 1–9, 20 + AlphaXiv Pass 1 |
| [2511.02243.pdf](2511.02243.pdf) | *When Modalities Conflict* (Zhang et al., 2025) | Competency conditioning precedent; $\Delta H_{\text{rel}}$ balance points | Dossier pp. 1–8 + AlphaXiv Pass 1 |
| [2503.02199.pdf](2503.02199.pdf) | *Words or Vision* (Deng et al., 2025) | Modality bias & weak prompt control (~2.6 pp shift) | Dossier + AlphaXiv Pass 2 |
| [2504.08974.pdf](2504.08974.pdf) | *Mixed Signals* (Pezeshkpour et al., 2025) | Task/difficulty-dependent bias (+56.8 to −74.4) | Dossier + AlphaXiv Pass 2 |
| [2602.14518.pdf](2602.14518.pdf) | *Diagnosing Knowledge Conflict* (Tang et al., 2026) | Truth-anchor directional steering asymmetry | Dossier + AlphaXiv Pass 2 |
| [2606.28273.pdf](2606.28273.pdf) | *Vision-Default, Prior-Override* (Lietzow et al., 2026) | Perception vs. parametric memory sparse prior-head ablation | Dossier + AlphaXiv Pass 2 |
| [2505.23945.pdf](2505.23945.pdf) | *Bias & CoT Faithfulness of L(V)LMs* (Balasubramanian et al., 2025) | Visual bias under-articulation & abrupt CoT flips | Dossier + AlphaXiv Pass 2 |
| [2603.01437.pdf](2603.01437.pdf) | *Post-Hoc Reasoning in Chain of Thought* (Cox, Kianersi & Garriga-Alonso, ICML 2026 Wkshp) | Explains pre-CoT probe AUC drop when CoT computes answer (supports D1) | AlphaXiv Pass 2 + **Post-v5 PDF audit §1.1** |
| [2510.27484.pdf](2510.27484.pdf) | *Thought Branches: Interpreting LLM Reasoning Requires Resampling* (Macar et al., ICLR 2026) | Off-policy resilience & resampling vs. greedy single-rollout limitation | AlphaXiv Pass 2 + **Post-v5 PDF audit §1.2** |
| [2307.13702.pdf](2307.13702.pdf) | *Measuring Faithfulness in Chain-of-Thought Reasoning* (Lanham et al., 2023) | Classic CoT interventions, inverse scaling, Footnote 3 prefix-edit rationale | AlphaXiv Pass 2 + **Post-v5 PDF audit §1.3** |
| [2609.25366.pdf](2609.25366.pdf) | *From Decorative to Load-Bearing* (Jia & Mu, TMLR 2026) | Task-difficulty CoT sensitivity, `T=0` greedy continuation, `κ = 1.000` human validation | AlphaXiv Pass 2 + **Post-v5 PDF audit §1.4** |
| [2026.magmar-main.3.pdf](2026.magmar-main.3.pdf) | *CMC-Bench: When Image and Text Disagree in Multimodal RAG* (Catapang, MAGMaR 2026) | Multimodal RAG ChartQA/MMMU conflict benchmark (for Ch. 2 Related Work & §1.1 novelty boundary) | AlphaXiv Pass 2 + **Post-v5 PDF audit §1.5** |
| [2606.22862.pdf](2606.22862.pdf) | *Chains That See, Answers That Don't* (Fan, Li & Zhuang, EvalMG @ SIGIR 2026) | Ch. 2 lead: prompt-forced CoT vs. prefix-forcing, strict/permissive regex coercion, post-hoc `±5 pp` | **Post-v5 PDF audit §2.1** |

### 1b. A-graded papers added by the 2026-11-15 audit (not core; see [lit-audit-2026-11-15.md](lit-audit-2026-11-15/lit-audit-2026-11-15.md) §2)

| File | Short name | Why it matters | Audit coverage |
|---|---|---|---|
| [2609.00550.pdf](2609.00550.pdf) | *Same Semantics, Different Outcome* (Lee, Yoon & Kim, Findings EMNLP 2026) | Rendered-passage image vs typed text; order flips the winning modality in Qwen2.5-VL-7B | Full text, §3–4, Table 1 |
| [2610.30953.pdf](2610.30953.pdf) | *Reasoning–Action Coupling in Driving VLAs* (Manalu et al., 2026) | Own-reasoning edits with paraphrase-subtracted contrast + re-injection check; partial precedent for component (a) | Full text, §1, §3, Table 1 |
| [2610.20805.pdf](2610.20805.pdf) | *When Reasoning Traces Conflict with Evidence* (Li, Shi & Li, 2026) | Own-thinking-block trace dominates evidence; verify instruction fails; formal novelty threat (partial a + c) | Full text, §1–3, §5 |
| [2609.29278.pdf](2609.29278.pdf) | *Reasoning Instructions Can Break Answer Decoding in VLMs* (Li, Qiu & Xu, 2026) | CoT-prefix scoring failure in Qwen2.5-VL-3B/7B; supports D1 | Full text |
| [2606.12747.pdf](2606.12747.pdf) | *Prefill Awareness in LLMs* (Wang et al., 2026) | Models revert from off-preference prefills; H₀ limitation | Abstract, §1, results summary |
| [2610.37070.pdf](2610.37070.pdf) | *Correctness Conditioning as Selection in CoT Faithfulness Evaluation* (Pan & Pan, 2026) | Selection changes the estimand population; competency-conditioning limitation | Abstract, §1–2 |

### 1c. Cited B-graded methodology PDFs downloaded post-audit (`Docs/Paper/*.pdf`)

| File | Short name | Why it matters | Verification status |
|---|---|---|---|
| [2603.20172.pdf](2603.20172.pdf) | *Measuring Faithfulness Depends on How You Measure* (Young, 2026) | Classifier/parser choice changes faithfulness estimates (§6.2 three-parser & `_MATH_FINAL_ANSWER` rationale) | Downloaded; first page verified + repo inspected (`ricyoung/cot-faithfulness-open-models`) |
| [2610.23700.pdf](2610.23700.pdf) | *Equivalence testing and run-count design for stochastic ML experiments* (Knopov & Shvai, 2026) | General ML TOST CI-inside-margin precedent (§7.3) | Downloaded; first page verified |
| [2610.00054.pdf](2610.00054.pdf) | *The First Token Is Not the Verdict* (Villuri et al., 2026) | Likelihood readout vs. full generation mismatch supporting D1 | Downloaded; first page verified |

---

## 2. Gated Ch. 2 Related-Work Lead (`[PDF Not Available]`)

- *Same Reasoning, Different Words: Testing Linguistic Invariance in Chain-of-Thought Monitoring* (Joe Smith, TAE @ NeurIPS 2026, OpenReview `uul4iRQSJ2`, `HTTP 403` blocked) — audited strictly from the official NeurIPS workshop abstract and author CV in [post-v5-pdf-audit.md](post-v5-pdf-audit/post-v5-pdf-audit.md) §2.2.
- **Core PDFs still missing:** **0** (`19/19` core sources + `2606.22862.pdf` downloaded and verified).

---

## `Archive/` — not part of the v5 evidence base

Papers from earlier, abandoned topics (calibration / selective prediction / hallucination) and peer theses kept as formatting references. Do not cite these for v5 claims without re-checking relevance.

| Item | Content |
|---|---|
| `Causal_Source_Arbitration_VLM_Literature_Review.md/.pdf` | Old v3-era "30+ paper" review (4-arm factorial, placebo design). **Superseded.** |
| `CLASH - A Benchmark for Cross-Modal Contradiction Detection.pdf` | arXiv:2511.19199; contradiction-detection benchmark from topic selection. |
| `C3PO - …Omnimodal Models.pdf` | Cross-modal composition/counterfactual benchmark. |
| `13_Do_VLMs_See_What_Blind_User_Show_Them.md/.pdf` | VizWiz distribution-shift audit. |
| `Look Again Before You Abstain.pdf`, `Towards Statistical Factuality Guarantee for LVLMs.pdf`, `Unveiling Uncertainty … MLLM.pdf` | Abstention / calibration papers (old Bangla selective-prediction topic). |
| `Attention is all you need.pdf` | Background. |
| `15 Paper/` | Calibration & hallucination classics with `.md` text extractions (POPE object hallucination, Guo et al. calibration, selective classification, statistical factuality, MLLM uncertainty), plus `Paper.pdf` (unlabelled) and `Trustworthy_MLLM_Precise_Problem_Research_Report.docx`. |
| `2601.06002v2.pdf` + `AlphaXiv Paper Searching Report.md` | Text-only Long-CoT topology paper (`2601.06002v2`, Chen et al., Jan 2026) and its AlphaXiv search notes; audited and confirmed tangential / non-overlapping with v5. |
| `Abrar-s-Thesis-Paper/` + `Abrar's Thesis Paper.pdf` | Peer undergraduate theses (Abrar Jawad: Bangla telephonic synthetic data; Shariful Islam: mixed-precision QAT on medical imaging) with `.md` extractions, `assets/` figures, and an AI digest `Thesis_Complete_Reference_Report.md`. Useful only as **thesis format/structure examples**. |
