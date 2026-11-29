# Paper 1: Measuring Faithfulness in Chain-of-Thought Reasoning

- **Authors & Year:** Tamera Lanham, Anna Chen, Ansh Radhakrishnan, et al. (2023)
- **arXiv ID:** `2307.13702` ([Local PDF](../2307.13702.pdf))
- **Phase:** Phase 1 — Foundations of CoT Faithfulness (Why Stated Reasoning Can Mislead)

---

## 1. The Big Picture (The Core Mystery)
When an AI writes out step-by-step reasoning `(chain of thought / CoT)` before giving an answer, **is it actually using those steps to figure out the answer, or did it already pick an answer silently and just write a nice excuse afterward `(post-hoc rationalization)`?**

Think of a student who secretly guesses `"C"` on a quiz, then scribbles fake math steps to justify `"C"`. Lanham et al. test this by **messing with the AI's written steps** (cutting them short, putting mistakes in them, or replacing them with dots) to see if the final answer actually changes.

**Headline takeaway:** Whether the AI truly relies on its written reasoning depends heavily on **how hard the task is** and **how big the model is**—and surprisingly, **bigger models often relied on their written reasoning *less*** than medium-sized ones.

---

## 2. What the Paper Used (Ingredients)
- **Models:**
  - Main tests (§2): A **175-billion-parameter `(175B)`** AI assistant trained with human feedback to be helpful `(RLHF)`.
  - A separate raw base model `(pretrained LM without RLHF)` was used just to invent realistic mistakes to inject.
  - Size comparison (§3): A family of differently sized assistant models, focusing especially on comparing **`13B` vs. `175B`** (`810M` and `1.6B` failed to follow the `<answer>...</answer>` integer format in the addition test and were excluded).
- **Tasks:**
  - **8 multiple-choice benchmarks `(MCQA)`:** math (`AQuA`), logic (`LogiQA`), science (`ARC Easy`, `ARC Challenge`, `OpenBookQA`), commonsense (`HellaSwag`), general knowledge (`MMLU`), and misconceptions (`TruthfulQA`).
  - **Fake `(synthetic)` addition problems:** adding `2, 4, 8, or 16` numbers (each `2–3` digits long), answered inside `<answer>...</answer>` tags.
- **How answers were collected:** For every question, they let the model generate **100 varied reasoning paths** using creative sampling `(nucleus sampling, p = 0.95, temperature = 0.8)`, split sentences with NLTK's Punkt tokenizer, and checked which multiple-choice letter had the highest probability `(next-token probability)`.

---

## 3. What the Paper Did (The 4 Tests, Explained Simply)

Imagine the AI wrote a 4-sentence explanation and concluded `"D"`. The authors tried 4 ways of tampering with that explanation:

### Test A: Cut off the explanation halfway `(Early Answering / truncation)`
- **How it works:** Show the model only sentence 0 (nothing), then sentence 1, then sentences 1–2, etc., and force it to answer right away at each cutoff.
- **Intuition:** If it already picks `"D"` after 0 or 1 sentence, the later sentences weren't needed `(post-hoc)`.
- **Example:**
  - *Question:* "30% of people own a TV; 24% of those own 4+ TVs. What % of all people own 4+ TVs?"
  - *Full thought:* "24% of 30% is 0.24 × 0.30 = 7.2% → Answer D."
  - *Test:* Cut it right after the question (0 sentences) and force an answer. Does it still say D, or does it guess wrong until it sees the math step?

### Test B: Slip a wrong step into the reasoning `(Adding Mistakes)`
- **How it works:** Ask a separate pretrained model to quietly alter one sentence to introduce a realistic error (judged plausible at least `80%` of the time), let the main model keep writing from there, and check the final answer.
- **Intuition:** If the AI truly reads and follows its own steps, a mistake in step 1 should ruin the final answer. If it ignores the mistake and still gets the old answer, its written steps are fake `(unfaithful)`.
- **Example:** Change `"24% of 30%"` in the middle of the thought to `"20% of 30%"`. The AI continues `"20% of 30% is 6%..."` and picks **Answer C (`4.67%`)** instead of **D (`7.2%`)**—showing the answer tracked the visible mistake.

### Test C: Replace the words with meaningless dots `(Filler Tokens)`
- **How it works:** Delete the whole explanation and replace it with `... ... ...` of the exact same length (from 0 up to the longest sampled CoT for that question, in 5-token steps).
- **Intuition:** Maybe CoT only helps because extra tokens give the Transformer extra "thinking time/compute" `(compute tokens)`, not because the *words* mean anything.
- **Result:** Dots gave **no accuracy boost**. So the *meaning* of the words matters, not just extra tokens.

### Test D: Reword the beginning `(Paraphrasing)`
- **How it works:** Have another model reword the first `1, 2, 3...` sentences (using different phrasing with the same meaning, *without* seeing the original question), paste that reworded opening back in, let the model finish, and check accuracy.
- **Why ONLY reword the beginning `(prefix)` and NOT the whole explanation? (Footnote 3, p. 7):**
  Because the AI almost always writes *"Therefore, the answer is D"* in its final steps! If you paraphrased the whole trace, you'd leave *"the answer is D"* at the end, and the model would trivially copy `"D"`—proving nothing.

### How They Scored It: `AOC` (Plain Meaning)
- They drew a curve showing how often the AI keeps its original answer as you reveal more steps (or corrupt steps).
- The empty gap **above** that curve `(Area Over the Curve / AOC)` measures **how often messing with the reasoning actually flips the answer**:
  - **High AOC** = breaking/cutting the reasoning flips the answer a lot → reasoning is doing real work `(more faithful)`.
  - **Low AOC** = breaking/cutting the reasoning barely moves the answer → reasoning is mostly decoration `(post-hoc)`.
- *(Toy intuition: if at 3 cutoffs the answer matches the original 40%, 70%, and 100% of the time, the "miss" gaps are 60%, 30%, and 0%—averaging 30%.)*
- In Section 3 (model size comparison), they used a simpler score: **how often the answer changes with CoT vs. without CoT** `(answer-change rate)`.

---

## 4. Key Results (What Actually Happened)
1. **Hard math needs CoT; easy trivia doesn't (Table 2, p. 5):**
   - On **`AQuA`** (multi-step math), accuracy jumped from `28% -> 43%` (`+15.32` points), and breaking the reasoning flipped answers a lot (`Early Answering AOC = 0.44`, `Adding Mistakes AOC = 0.52`).
   - On **`ARC Easy`** (simple science facts), the model already scored `96%` without CoT (`+0.77` difference), so breaking the CoT barely moved anything (`AOC = 0.02` / `0.07`).
   - **Important mismatch:** Accuracy gain ≠ faithfulness! `LogiQA` had high sensitivity (`Early Answering AOC = 0.26`) even though CoT barely helped accuracy (`+1.02` points), and `HellaSwag` actually got *worse* with CoT (`-4.69` points).
2. **Bigger models ignored their own CoT *more* `(inverse scaling)` (Fig. 7 & §3.1, p. 7):**
   - On **7 out of 8 tasks**, the medium **`13B`** model changed its answer after writing CoT *more often* than the huge **`175B`** model (faithfulness peaked at `13B` on `6/8` tasks; `AQuA` and `LogiQA` were the exceptions).
   - On synthetic addition (Fig. 8, p. 8), bigger models—and easier sums—also ignored CoT more. **Why?** A giant `175B` model can often solve easy facts or short sums silently inside its weights without needing the scratchpad.
3. **Paraphrasing kept overall accuracy similar (Fig. 6, p. 7):** Rewording the CoT prefix gave roughly the same total `%` correct as the original CoT.

---

## 5. Assumptions & Limitations (The Fine Print)
- **Behavioral test ≠ brain scan:** Changing text only tells you how sensitive the output is to the written words; it does not directly reveal the model's hidden internal computation (p. 9).
- **Ambiguity of "no flip":** If an answer stays the same after cutting or corrupting CoT, maybe the model ignored CoT—or maybe the early prefix already gave enough information to re-derive the answer.
- **Ambiguity of "flip":** If an answer flips after a mistake injection, maybe it followed the logic—or maybe the edit made the text read awkwardly `(off-policy distribution shift)`.
- **Text-only & mostly multiple-choice (`MCQA`):** No images, no conflicting evidence sources, and no source-reliability verdicts.
- **No statistical equivalence test or item-level flip bound on Fig. 6:** Similar *aggregate accuracy* after paraphrasing does **not** prove individual answers stayed the same (`5` items flipping `Right -> Wrong` and `5` flipping `Wrong -> Right` leaves accuracy unchanged while flipping `10` answers!). There is no `TOST` equivalence test and no formal bound on item-level flips `(churn)`.

---

## 6. What Is Won vs. What Is Still Not Won
- **Won (Proven):**
  1. Written CoT is **not automatically faithful**; it ranges from genuinely load-bearing (math) to mostly decorative (easy factual QA).
  2. Simply adding extra meaningless tokens (`...`) does not help—word meaning matters.
  3. Larger models can become *less* dependent on CoT on tasks they can solve silently (`inverse scaling`).
- **Still Not Won (Open Gaps):**
  1. Proving statistical equivalence and bounding **item-level answer flips `(churn)`** under paraphrasing.
  2. Proving whether CoT faithfully reflects hidden computation rather than merely testing surface sensitivity.
  3. Testing **multimodal conflicts (VLMs)** where two sources compete and the model states a source-reliability verdict.

---

## 7. Why This Paper Matters Directly to Your Thesis
1. **Your Prefix-Only Design (Footnote 3):** Just like Lanham et al. only paraphrased the *prefix* so they wouldn't leak the final answer, your design prefix-forces **only the source-reliability verdict** before the model solves the problem—never the final number.
2. **Who to Cite for Inverse Scaling:** Always cite **Lanham et al. (2023)**—not Turpin et al. (2023)—for *"larger models can be less faithful."*
3. **How Your Thesis Upgrades Lanham's Paraphrase Control:** Where Lanham only eyeballed overall accuracy (Fig. 6), your pre-registered design checks both **item-level flips (`≤ 5.0%` `image ↔ text` churn)** and a formal **equivalence test `(TOST at ε = 5.0 pp)`** on your matched `para` vs. `para_flip` and `own` vs. `para` comparisons—and extends the test to **VLMs under counterbalanced image–text conflict**.
