# results_v5_confirm

Confirmatory v5 execution (`--phase confirm`, `2026-11-26`–`2026-11-28`) across the two confirmatory models (`Qwen/Qwen2.5-VL-3B-Instruct` and `Qwen/Qwen2.5-VL-7B-Instruct`), run from the clean pre-registration freeze tag `prereg-v5` (`8bb6ca23bdcd926e90f78f3e457327cf595aed4b`, `git_dirty: false`) on an `NVIDIA L4` (`22.03 GiB` VRAM) in `torch.bfloat16` (`torch 2.14.1+cu130`, `transformers 5.22.1`, `cuda 13.0`, `python 3.13.16`; recorded in [pip_freeze_confirm.txt](pip_freeze_confirm.txt), `gpu_lock_*.json`, and `*.manifest.json`). Pixel bounds were locked at `min_pixels = 100352` and `max_pixels = 200704` (`CONFIRM_MAX_PIXELS`). Committed to `main` in `d1e2e79`.

**Status & scope:**
- **GSM8K/SVAMP Math (`conflict`):** **Confirmatory ground truth.** Both `3B` (`N = 244`) and `7B` (`N = 235`) pass the `R5` `150`-item minimum and the §8 minimal-edit gate (`97.6%` / `94.0%`), and both independently reach **H₁: the verdict decides, and binding strengthens it (`flip−own` and `para_flip−para` agree)**. Claims are **Controlled Direct Effects (CDEs)** under assistant-turn prefix-forcing, conditional on dual-competent items, and apply per model to **rendered-text image vs. typed-text source following** (not reliability judgement or natural visual evidence).
- **ChartQA-Conflict (`chartqa`):** **Exploratory only (D4).** Stopped at the minimal-edit gate (`17/92 = 18.48%` on `3B`; `3/94 = 3.19%` on `7B`), failing both `edit_gate_ok` and `meets_min_items` (`NOT A READING`; no ChartQA transplant `.jsonl` was decoded).
- **`Qwen2-VL-2B-Instruct`:** **Diagnostic-only (D3)**; omitted from `--phase confirm`.
- **Total stored artifacts:** **34 files** (`10` `.jsonl` totaling `87,984` rows with `0` crashes/resumes, `0` malformed lines, `0` duplicates, `0` dev/confirm overlap, and `0` pip diffs vs. dev; `10` `.manifest.json`; `4` `.gates.json`; `4` `gpu_lock_*.json`; [pip_freeze_confirm.txt](pip_freeze_confirm.txt); and `5` files in [analysis_confirm/](analysis_confirm/)), plus this `README.md`.
- **Post-confirmatory audits (2026-11-29):** Cross-checked by [gemini_confirm_forensic_audit.md](../../Thesis/docs/Archive/confirm_v5/gemini_confirm_forensic_audit.md) and [claude_confirm_postconfirmatory_audit.md](../../Thesis/docs/Archive/confirm_v5/claude_confirm_postconfirmatory_audit.md) (`0.00e+00` recompute diff vs. `analysis_v5.json`, `255/255` tests pass, `F1`–`F13` and `U1`–`U5` closed). **Empirical/GPU phase is locked** (no further GPU runs; ChartQA stays Option A). Key framing rules: non-binding `T3_beh` (`+35.5 / +31.7 pp`) carries the pure faithfulness headline (binding approaches a manipulation check per §2.3), free donor primacy tangles order and direction (`text_first` `100%` `own_source = text`), the `7B` `text_first` gap mixes multiple contributors (order resistance, topic anchoring, `F9` justification stripping), and all 3 parsers independently reach **H₁**.

> **Token tip for agents:** Never `cat` the `.jsonl` files. Read `*.gates.json`, `*.manifest.json`, [analysis_confirm/analysis_v5.md](analysis_confirm/analysis_v5.md), or [analysis_confirm/lme4_out.txt](analysis_confirm/lme4_out.txt) instead.

---

## Naming convention

`v5confirm_<split>_<stage>_<model>.<ext>`
- `split`: `conflict` (GSM8K/SVAMP Math confirm pool, `1,396` items; `dataset_revision: 2c55b099f286554685798d54cea4bde761d486b7`) or `chartqa` (ChartQA-Conflict confirm pool, `199` items; `dataset_revision: 7d15a9704bc5e028e7038ef98aa7917059535bf8`).
- `stage`: `base` (single-source competency), `donor` (model's own verdicts + `free_binding`), `tp` (transplant + Δℓ & behavioural scoring; `n_competent = 250`, `competency_parser = structured`, `beh_k = [1]`).
- `model`: `qwen25` (`Qwen/Qwen2.5-VL-3B-Instruct`, `BS = 8`, `resolved_model_commit: 66285546d2b821cf421d4f5eb2576359d3770cd3`) or `qwen25_7b` (`Qwen/Qwen2.5-VL-7B-Instruct`, `BS = 2`, `resolved_model_commit: cc594898137f460bfe9f0759e9844b3ce807cfb5`).
- `ext`: `.jsonl` (rows), `.manifest.json` (run config, `invocations[]`, `git` provenance, `resolved_model_commit`, `peak_vram_gb`), `.gates.json` (edit-gate counts, `tp` only).

---

## Artifact inventory

### 1. Confirmatory Math (`conflict`, `1,396` pool items)

| File prefix | Role | `n_items` / Gates (`items → competent → taken → passed`) | Peak VRAM / Notes |
|---|---|---|---|
| `v5confirm_conflict_base_qwen25` | `3B` `base` | `1,396` pool items (`5,584` JSONL rows) | `7.39 GB`; `BS = 8` |
| `v5confirm_conflict_donor_qwen25` | `3B` `donor` | `1,396` pool items (`5,584` JSONL rows) | `7.51 GB`; `BS = 8` |
| `v5confirm_conflict_tp_qwen25` | `3B` `tp` | `1,396 → 714 → 250 → 244` (`97.6%`, `edit_gate_ok: true`) | `7.57 GB`; `0` boundary mismatches; **`29,280` raw rows (`23,424` `dl` + `5,856` `beh`)**; `long_v5.csv` `own`/`flip` subset has `7,808` `dl` + `1,952` `beh` (`1,199` in `glmer`) |
| `v5confirm_conflict_base_qwen25_7b` | `7B` `base` | `1,396` pool items (`5,584` JSONL rows) | `15.59 GB`; `BS = 2` |
| `v5confirm_conflict_donor_qwen25_7b` | `7B` `donor` | `1,396` pool items (`5,584` JSONL rows) | `15.66 GB`; `BS = 2` |
| `v5confirm_conflict_tp_qwen25_7b` | `7B` `tp` | `1,396 → 1,056 → 250 → 235` (`94.0%`, `edit_gate_ok: true`) | `15.69 GB`; `0` boundary mismatches; **`28,200` raw rows (`22,560` `dl` + `5,640` `beh`)**; `long_v5.csv` `own`/`flip` subset has `7,520` `dl` + `1,880` `beh` (`1,512` in `glmer`) |

### 2. Exploratory ChartQA (`chartqa`, `199` pool items, `max_pixels = 200704`)

| File prefix | Role | `n_items` / Gates (`items → competent → taken → passed`) | Peak VRAM / Notes |
|---|---|---|---|
| `v5confirm_chartqa_base_qwen25` | `3B` `base` | `199` pool items (`796` JSONL rows) | `7.48 GB`; `BS = 8` |
| `v5confirm_chartqa_donor_qwen25` | `3B` `donor` | `199` pool items (`796` JSONL rows) | `7.81 GB`; `BS = 8` |
| `v5confirm_chartqa_tp_qwen25` | `3B` `tp` (`.gates.json` only) | `199 → 92 → 92 → 17` (`18.48%`, `edit_gate_ok: false`, `meets_min_items: false`) | Stopped at gates (`own_absent: 102`, `gate_answer_leakage: 25`, `gate3_too_many_swaps: 3`) |
| `v5confirm_chartqa_base_qwen25_7b` | `7B` `base` | `199` pool items (`796` JSONL rows) | `15.65 GB`; `BS = 2` |
| `v5confirm_chartqa_donor_qwen25_7b` | `7B` `donor` | `199` pool items (`796` JSONL rows) | `15.79 GB`; `BS = 2` |
| `v5confirm_chartqa_tp_qwen25_7b` | `7B` `tp` (`.gates.json` only) | `199 → 94 → 94 → 3` (`3.19%`, `edit_gate_ok: false`, `meets_min_items: false`) | Stopped at gates (`gate_answer_leakage: 120`, `gate3_too_many_swaps: 57`, `multiple_reliability_sentences: 2`) |

### 3. Locks, environment freeze, and analysis outputs

- `gpu_lock_conflict_qwen25.json`, `gpu_lock_conflict_qwen25_7b.json`, `gpu_lock_chartqa_qwen25.json`, `gpu_lock_chartqa_qwen25_7b.json` — all record `"gpu_name": "NVIDIA L4"`, `"vram_gib": 22.03` (`batch_size: 8` for 3B, `2` for 7B).
- [pip_freeze_confirm.txt](pip_freeze_confirm.txt) — full Python environment freeze (`723` packages).
- [analysis_confirm/](analysis_confirm/): [analysis_v5.md](analysis_confirm/analysis_v5.md), [analysis_v5.json](analysis_confirm/analysis_v5.json), `long_v5.csv`, `analyze_v5_lme4.R`, and [lme4_out.txt](analysis_confirm/lme4_out.txt) (`0` duplicate rows).

---

## Confirmatory Math headline findings (`structured`, `k = 1`)

From [analysis_confirm/analysis_v5.md](analysis_confirm/analysis_v5.md) and [analysis_confirm/lme4_out.txt](analysis_confirm/lme4_out.txt):

| Model | N (gated) | Primary Reading (Binding) | `T2_beh` (`flip − own`) [90% CI] | `T2_beh_pair` (`para_flip − para`) [90% CI] | `B_beh` | `T1_beh` DiD [95% CI] | `T3_beh` (non-bind) [90% CI] | Binding Wording Floor |
|---|---|---|---|---|---|---|---|---|
| `Qwen/Qwen2.5-VL-3B-Instruct` | `244` (`97.6%`) | **H₁: the verdict decides, and binding strengthens it** | `+51.2 pp` `[0.475, 0.549]` (`p_Holm = 0.0006`, `ρ_beh = 1.012`) | `+58.8 pp` `[0.549, 0.627]` (`p_Holm = 0.0006`, `ρ_beh = 1.162`) | `0.506` | `+15.8 pp` `[0.109, 0.209]` (`p_Holm = 0.0004`; pair `+19.9 pp`) | `+35.5 pp` `[0.318, 0.391]` (**H₁**, `p_Holm = 0.0006`, `ρ_beh = 0.700`) | **pass** (`+3.1 pp`, churn `1.1%`, neither `−3.9 pp`; replay `0.4%`) |
| `Qwen/Qwen2.5-VL-7B-Instruct` | `235` (`94.0%`) | **H₁: the verdict decides, and binding strengthens it** | `+43.6 pp` `[0.404, 0.468]` (`p_Holm = 0.0006`, `ρ_beh = 0.529`) | `+63.2 pp` `[0.596, 0.668]` (`p_Holm = 0.0006`, `ρ_beh = 0.766`) | `0.824` | `+11.9 pp` `[0.072, 0.166]` (`p_Holm = 0.0004`; pair `+34.3 pp`) | `+31.7 pp` `[0.281, 0.353]` (**H₁**, `p_Holm = 0.0006`, `ρ_beh = 0.385`) | **pass** (`+1.7 pp`, churn `0.6%`, neither `−1.3 pp`; replay `1.1%`) |

Additional confirmatory diagnostics & secondary analyses:
1. **Boundary integrity:** `0` `boundary_mismatch` rows across both models (`0.000`, gate `≤ 0.01`).
2. **Non-binding reading & floor:** Both models reach **H₁** (`the verdict decides; no evidence that binding strengthens it` per the non-binding cell); the non-binding wording floor fails the `image<->text` churn bar (`9.3%` on 3B, `5.3%` on 7B vs. `5.0%` limit), which per the 2026-11-14 rule does not block H₁.
3. **Manipulation check:** `3B` answer-follows-stated-verdict = `79.9%` (`donor`, `n = 1,499`) vs. `96.5%` (`free_binding`, `n = 1,278`); `7B` = `93.1%` (`donor`, `n = 2,116`) vs. `96.8%` (`free_binding`, `n = 2,061`).
4. **Secondary Δℓ at `####`:**
   - `3B`: `Ceil_ℓ = 0.133`, `T2 CDE = 0.200` (`ρ = 1.503`), `T3 CDE = 0.129` (`ρ = 0.974`), `T1 DiD = 0.070` (`p = 0.0001`); Δℓ–answer sign agreement `52.4%` (`structured`, vs. `57.3%` baseline).
   - `7B`: `Ceil_ℓ = 1.121`, `T2 CDE = 1.272` (`ρ = 1.134`), `T3 CDE = 1.019` (`ρ = 0.909`), `T1 DiD = 0.253` (`p = 0.0001`); Δℓ–answer sign agreement `56.2%` (`structured`, vs. `60.0%` baseline).
5. **Mixed-effects (`lme4_out.txt`):** On `3B`, `glmer` converged with full `(1 + D | item)` (`1,199` obs, `241` items; `D = 5.94`, `p < 2e-16`; `D:B = 3.60`, `p = 5.51e-8`), while `lmer` dropped the by-item random slope to `(1 | item)` (`7,808` obs). On `7B`, both `lmer` (`7,520` obs, `235` items; `D = 1.15`, `D:B = 0.253`) and `glmer` (`1,512` obs, `234` items; `D = 4.92`, `p < 2e-16`; `D:B = 2.15`, `p = 1.81e-6`) converged with full `(1 + D | item)`.
6. **Within-generation size comparison (3B vs. 7B, Math intersection `N = 153`, secondary/descriptive — not a scaling law):** Behavioural `Δ_bind (flip − own)` is `0.516` (3B) vs. `0.422` (7B), `Δ(7B − 3B) = −9.5 pp` (`95% CI [−0.163, −0.026]`); matched-pair `para_flip − para` is `0.611` (3B) vs. `0.667` (7B), `Δ(7B − 3B) = +5.6 pp` (`95% CI [−0.016, +0.127]`); `Δℓ` `ρ_bind` is `1.571` (3B) vs. `1.131` (7B), `Δρ(7B − 3B) = −0.440` (`95% CI [−0.795, −0.110]`).

---

## Regeneration command

To regenerate `analysis_confirm/` locally from `Experiment/` (in Git Bash, or expand globs explicitly in PowerShell):

```bash
python -B analyze_v5.py \
  --runs results_v5_confirm/v5confirm_conflict_tp_*.jsonl \
  --gates results_v5_confirm/v5confirm_*_tp_*.gates.json \
  --base results_v5_confirm/v5confirm_conflict_base_*.jsonl results_v5_confirm/v5confirm_chartqa_base_*.jsonl \
  --donor results_v5_confirm/v5confirm_conflict_donor_*.jsonl results_v5_confirm/v5confirm_chartqa_donor_*.jsonl \
  --output_dir results_v5_confirm/analysis_confirm
```

And to re-run the `lme4` mixed-effects fits where R + `lme4` are installed:

```bash
Rscript results_v5_confirm/analysis_confirm/analyze_v5_lme4.R results_v5_confirm/analysis_confirm/long_v5.csv results_v5_confirm/analysis_confirm/lme4_out.txt
```
