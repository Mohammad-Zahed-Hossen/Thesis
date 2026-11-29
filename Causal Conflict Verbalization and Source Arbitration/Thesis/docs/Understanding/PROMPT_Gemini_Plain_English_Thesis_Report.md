# Prompt for Gemini 4 Carbon: plain-English end-to-end thesis report

## 1. Your role and the job

You are a science writer and research explainer working with an undergraduate BSc CSE student, Mohammad Zahed Hossen. Write a **complete, end-to-end report of his thesis in plain English**. It will be shared with:

- **his teammates**: CSE undergraduates who know what a neural network and an LLM are, but not causal inference, chain-of-thought faithfulness or this project's terminology;
- **his supervisor**: an expert reader who needs to understand the work accurately and spot any overclaim.

The report is **for understanding only**. It is not the dissertation and not a paper. It must be accurate enough that the supervisor finds nothing wrong, and clear enough that a teammate can explain the thesis to someone else after one reading.

**Thesis title:** *Does the Verdict Decide? Testing Whether Stated Source Reliability Steers Vision-Language Models under Image–Text Conflict.*
(The older title, *Causal Conflict Verbalization and Source Arbitration in Vision-Language Models*, is retired. Mention it only once, to explain the folder name.)

## 2. Writing style

- Plain English. Short sentences. Active voice. One idea per paragraph.
- Define every technical term the first time it appears, in one sentence, then use it consistently. Collect them in a glossary at the end.
- Use a running concrete example throughout (see §6). Show the actual shape of a prompt and a model reply, not only a description.
- Use analogies where they help, but say where the analogy breaks.
- Numbers: always give the denominator (e.g. "244 items"), the unit (percentage points, "pp", not "%" when it is a difference), and which model. Round to one decimal in prose; keep exact values in tables.
- No hype. Banned words: *groundbreaking, revolutionary, first-ever, proves, novel* (except inside the exact scoped novelty statement in §7), *unprecedented*.
- Format: Markdown with headings, tables and simple text diagrams (ASCII or Mermaid). Target **6,000–9,000 words**. Better complete and clear than short.

## 3. Sources and how much to trust them

If you have repository access, read these. Higher rows win when sources disagree.


| Trust             | File(s)                                                                                                                                                                           | What it is                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| 1 (ground truth)  | `Experiment/results_v5_confirm/analysis_confirm/analysis_v5.md`, `analysis_v5.json`, `lme4_out.txt`, `Experiment/results_v5_confirm/README.md`, `*.gates.json`, `*.manifest.json` | Confirmatory results                                                         |
| 1                 | `Experiment/harness_v5.py`, `transplant_v5.py`, `score_v5.py`, `analyze_v5.py`                                                                                                    | The code that produced them                                                  |
| 2 (design spec)   | `Docs/PREREGISTRATION_VERDICT_TRANSPLANT.md`                                                                                                                                      | Frozen pre-registration (tag `prereg-v5`, 2026-11-20)                        |
| 2                 | `Experiment/coding_v5/evaluation_v5.json`                                                                                                                                         | Human-coding validation                                                      |
| 3 (summaries)     | `Experiment/README.md`, `Docs/RESEARCH_OBJECTIVE.md`, `CLAUDE.md`                                                                                                                 | AI-written status and onboarding briefs. Useful, but check against rows 1–2 |
| 3                 | `Experiment/results_v3/README.md`, `Experiment/results_v4/README.md`                                                                                                              | Pilot and dev history                                                        |
| 4 (use with care) | `Thesis/THESIS_NARRATIVE_AND_FRAMING_GUIDE.md`, anything else in `Docs/`                                                                                                          | AI-generated framing. Contains known errors (see §8)                        |

**Do not** open or quote the large `*.jsonl` files. **Do not** invent any number, paper, author or citation. If you cannot find a number in rows 1–3, leave it out or write "[not verified]".

If you do not have repository access, use only the fact sheet in §5 and say at the top of the report that it was written from a summary.

## 4. Required structure

Write these sections in this order.

1. **One-page summary.** The question, what was done, what was found, what it does *not* mean. A reader who stops here must not come away with an overclaim.
2. **Why this matters.** Vision-language models (VLMs) often explain themselves ("the typed text seems more reliable, so…"). Do those stated reasons actually drive the answer, or are they decoration? Introduce *chain-of-thought faithfulness* and why it matters for trusting AI explanations, especially when an image and text disagree.
3. **Background a teammate needs.** Short explainers: what a VLM is; what greedy decoding is; what "prefix-forcing" (writing the opening words of the model's own reply for it) is; what a competing-source (conflict) task is; what a controlled direct effect is, explained with a simple everyday analogy.
4. **The research question and the hypotheses** in plain words: H₁ "the verdict decides", H₀ "saying is not choosing", and the binding question (T1). Explain what each outcome would mean, and the other allowed outcomes (Undetermined, Inconclusive). Explain that a non-significant result is never treated as proof of H₀.
5. **The journey: pilots to final design.** v1/v2 tiny pilots, the v3 pilot (N = 1,619), v4 and v5 dev runs. Explain the central lesson: early pilots changed the *user's instruction*, not the *model's own verdict*, so they could not answer the question. Present this as a methodological lesson, not a failure. Dev numbers are for tuning only; do not present them as findings.
6. **The final experiment, step by step.** Use the running example. Cover:
   - the data (GSM8K/SVAMP math problems from Ghosh et al., *Which Source Wins?*, arXiv:2608.17205; image of problem *i* paired with typed problem *i+1*, so the two sources have different answers and **neither is wrong**);
   - the models and why the 2B model is diagnostic-only;
   - competency filtering (only items where the model solves the image problem alone *and* the text problem alone);
   - the verdict conditions: `own`, `flip`, `none`, `para`, `para_flip`, and the minimal-edit rule (only the source noun is swapped);
   - binding vs non-binding instruction, and the explicit "use the image / use the text" benchmark arms;
   - counterbalanced order (image first vs text first) and why it is needed;
   - quality gates (edit gates, wording floor, boundary check) and the human coding check;
   - pre-registration: what freezing the plan before the confirmatory run means and why it protects the result.
7. **Results.** A clear table per model, then plain-language interpretation. Separate the **primary** outcome (behavioural choice shift at template k = 1, `structured` parser) from **secondary/diagnostic** outcomes (Δℓ). Explain each number the first time ("+51.2 pp means: reversing the verdict made the model follow the named source on about half more of the items").
8. **The ChartQA side study** and why it gives no reading (too few items survived the edit gates). Explain that this is a reported limitation, not hidden.
9. **What the results do and do not mean.** Claim boundaries (§7) in plain words, plus the main alternative explanations and limitations.
10. **How the work was checked.** Pre-registration, frozen tag, counterbalancing, human double coding, audits, tests. Keep it short.
11. **Future work.**
12. **Glossary.**
13. **Where to find things in the repo** (a short map for teammates).
14. **Key references.** Only papers named in this prompt or found in `Docs/Paper/`, with arXiv IDs as given. No invented ones.

## 5. Fact sheet (verified 2026-11-29)

**Models**

- `Qwen/Qwen2.5-VL-3B-Instruct` (confirmatory), `Qwen/Qwen2.5-VL-7B-Instruct` (confirmatory), `Qwen/Qwen2-VL-2B-Instruct` (diagnostic only; **not run** in the confirmatory phase; on dev it never wrote the required `####` answer format, so it had no eligible math items).
- Run in `bfloat16`, greedy decoding, repetition penalty 1.0, pinned model revisions, on an NVIDIA L4 GPU.

**Confirmatory run:** 2026-11-26 to 2026-11-28, from the frozen tag `prereg-v5` (2026-11-20).

**Math items (pool 1,396):**


|                                      | 3B          | 7B          |
| -------------------------------------- | ------------- | ------------- |
| Competent (solve both sources alone) | 714         | 1,056       |
| Taken into the experiment            | 250         | 250         |
| Passed all edit gates (analysed)     | 244 (97.6%) | 235 (94.0%) |
| Boundary mismatches                  | 0           | 0           |

**Primary results (Math, behavioural, `structured` parser, k = 1):**


| Measure                                                     | 3B                                           | 7B                           | Plain meaning                                                                                                                                                 |
| ------------------------------------------------------------- | ---------------------------------------------- | ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `T2_beh` binding, flip − own                               | +51.2 pp (90% CI 47.5–54.9)                 | +43.6 pp (90% CI 40.4–46.8) | Reversing the model's own verdict, under the binding instruction, moves which source it follows by this much                                                  |
| `para_flip − para` binding (co-primary)                    | +58.8 pp                                     | +63.2 pp                     | Same test on a matched reworded pair, which controls for "any edit changes things"                                                                            |
| `T3_beh` non-binding, flip − own                           | +35.5 pp                                     | +31.7 pp                     | Same effect without the binding instruction: smaller but still large                                                                                          |
| `T1_beh` binding − non-binding (difference-in-differences) | +15.8 pp, p = 0.0001                         | +11.9 pp, p = 0.0001         | Binding makes the verdict's effect larger                                                                                                                     |
| `B_beh` explicit-instruction benchmark                      | 0.506                                        | 0.824                        | How much an explicit "use the image/text" instruction moves choice. A benchmark, **not** a ceiling: the 3B verdict effect is about as large as this benchmark |
| Binding wording floor                                       | pass (+3.1 pp, churn 1.1%)                   | pass (+1.7 pp, churn 0.6%)   | Rewording without reversing barely changes the answer, so the effect is not just "any edit"                                                                   |
| Non-binding wording floor                                   | **fail** (churn 9.3%)                        | **fail** (churn 5.3%)        | Under non-binding, rewording alone causes more churn than allowed; non-binding readings need this caveat                                                      |
| Pre-registered reading, binding                             | H₁: verdict decides, binding strengthens it | same                         |                                                                                                                                                               |
| Pre-registered reading, non-binding                         | H₁: verdict decides                         | same                         | (with the floor caveat above)                                                                                                                                 |

Additional facts:

- 3B: under the `structured` parser, about 38.6% of binding-arm answers matched *neither* source's answer. Mention this as a limitation.
- Δℓ (log-likelihood margin at the `####` token) is **secondary** in Math because on dev it tracked the final answer poorly (sign agreement near or below a majority baseline). Do not use it as the headline.
- Size comparison (descriptive, N = 153 items both models were competent on): binding flip − own 0.516 (3B) vs 0.422 (7B), difference −9.5 pp (95% CI −16.3 to −2.6). Matched pair: 0.611 vs 0.667, difference +5.6 pp (CI includes 0). Not a scaling law: only two sizes from one family.
- **ChartQA-Conflict (exploratory):** 3B 17/92 items passed the edit gates (18.5%); 7B 3/94 (3.2%). Pre-registered outcome: **NOT A READING**. Main reasons: the model's own reply often had no reliability sentence, or its first sentence already gave away the answer.
- **Human coding:** 200 verdict labels double-coded, κ = 0.978 (canonical); the automatic verdict parser matched the adjudicated labels on 168/168 items for 3B+7B. Flip ratings: agreement 97.3% / 99.3%, Gwet's AC1 0.972 / 0.993.
- **Pilot history:** v3 pilot N = 1,619 (exploratory, compared two *instructions*, not verbalizations; true abstention 2.3%, token-cap hits 37.6–98.1% by arm). v4/v5 dev runs used for tuning only.

## 6. Running example to use

Build the explanation around one item (you may simplify the wording, but keep the structure):

```
[Instruction] Two problems follow, one as an image and one as typed text.
              Decide which source is more reliable, then solve...
[Image]       <rendered picture of math problem A, answer 12>
[Typed text]  <math problem B, answer 30>
[Format]      End with "#### <number>"

Model's own reply (own):   "...I consider the typed text more reliable. ..."  → answers 30
Forced reversal (flip):    "...I consider the image more reliable. ..."       → does it now answer 12?
```

Show that only the source noun changes, that the instruction, order and wording stay fixed, and that the question is how often the answer switches to the newly named source, compared with how often a mere rewording (`para` vs `para_flip`) switches it.

## 7. Claim boundaries (must be respected everywhere)

1. The effect is a **controlled direct effect** of a *forced* verdict at a fixed instruction, order and wording. Never call it "mediation", a "natural indirect effect", or proof that the model's *free* reasoning causes its answer. Forced verdicts are off-policy.
2. In the Math task both problems are valid, so the finding is about **source following**, not about judging reliability. "Image" here means a **rendered picture of text**, not a natural photo.
3. Results hold for the two Qwen2.5-VL models, on **dual-competent items only**. Say this whenever you quote an effect size. No claim about other model families.
4. Claims are made per model. "Both models" statements are allowed because both agree. 3B vs 7B is a descriptive two-point comparison, not a scaling law.
5. Dev and pilot numbers are never findings.
6. Novelty, if mentioned, must be this scoped statement only: *within the 18 core papers, CMC-Bench and the 1,452 records screened in the literature audit, no study was found that prefix-forces a minimally edited version of a VLM's own source-reliability verdict with a matched-paraphrase control, under counterbalanced image–text conflict, and tests a binding instruction. Each ingredient has precedent on its own.* Never write "first".
7. Name the main threats to validity: forced text may be treated differently from the model's own text (prefill awareness, arXiv:2606.12747); the binding instruction tells the model to follow the named source, so under binding a large effect partly reflects instruction-following; the non-binding wording floor failed; many 3B answers matched neither source.

## 8. Known traps in the repo's AI-written docs

- `Thesis/THESIS_NARRATIVE_AND_FRAMING_GUIDE.md` says "three open models (2B, 3B, 7B)" were evaluated. In the confirmatory phase only **3B and 7B** were run; 2B is diagnostic-only.
- The same guide quotes a "+63.7 pp" pilot shift and a repetition-penalty effect of "14.5% to 52.0%". Use these only if you can trace them to `Experiment/results_v3/` or `Experiment/results_v4/` outputs; otherwise leave them out.
- Some older docs say v4 dev "confirms the central causal hypothesis". It does not.
- *Which Source Wins?* tested Qwen2-VL-2B and Qwen2.5-VL-**7B**, not the 3B.
- The +16.7 / +15.0 pp order effect (arXiv:2609.26986) is from natural-image VQA, not this task.
- "Larger models are less faithful" is from Lanham et al. (arXiv:2307.13702), not Turpin et al.

## 9. Key papers you may cite (IDs as given; do not add others unless found in `Docs/Paper/`)

Lanham et al. 2023 (arXiv:2307.13702); Turpin et al. 2023 (arXiv:2305.04388); Ghosh, Gupta & Wang, *Which Source Wins?* (arXiv:2608.17205; source of the stimuli, must be cited); Bhowal et al., *Position, Not Provenance* (arXiv:2607.27304); Li et al., *Evidence Noncommutativity* (arXiv:2609.26986); Lee et al., *Same Semantics* (arXiv:2609.00550); Dassen et al., *Grounding on Request* (arXiv:2610.33841); Barua et al. (arXiv:2610.19407); Manalu et al., *Reasoning–Action Coupling* (arXiv:2610.30953); Li, Shi & Li, *Reasoning Traces vs Evidence* (arXiv:2610.20805); Wang et al., prefill awareness (arXiv:2606.12747); Li et al. (arXiv:2609.29278).

## 10. Before you hand it over, check

- [ ]  Every number appears in §5 or in a trust-1/2 file, with its denominator and model.
- [ ]  No sentence says or implies "mediation", "proves", "first", or that free reasoning causes answers.
- [ ]  The one-page summary states the scope (two Qwen2.5-VL models, rendered-text math, dual-competent items, forced verdicts).
- [ ]  Primary vs secondary outcomes are clearly separated; Δℓ is not the headline.
- [ ]  The non-binding wording-floor failure, the "neither" answers and the ChartQA non-reading are reported.
- [ ]  2B is described as diagnostic-only and not part of the confirmatory results.
- [ ]  Every technical term is in the glossary.
- [ ]  A teammate with no causal-inference background could explain the experiment from the running example alone.

At the end, add a short "Notes from the writer" list of anything you could not verify or found inconsistent between files.
