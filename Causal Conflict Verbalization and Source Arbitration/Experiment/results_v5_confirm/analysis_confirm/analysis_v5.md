# v5 analysis

Δℓ is image minus text. CDE is oriented toward the source the reversed verdict names.

## Qwen/Qwen2.5-VL-3B-Instruct | math | confirm

- Role: **confirmatory**; primary outcome: **behaviour** (headline Math parser: `structured`)
- Items: 244; analysed: 244; meets R5 minimum: True
- Boundary mismatches: 0 rows (0.000; gate ≤ 0.01)
- **PRIMARY (D1) — ΔP(follow reversed verdict) at k=1 (`structured`):**
  - T1_beh (flip−own DiD, bind−nonbind) = 0.158 (95% CI [0.109, 0.209]), p = 0.0001, Holm p = 0.0004
  - Co-primary T1_beh matched-pair (para_flip−para DiD) = 0.199 (95% CI [0.148, 0.252]), p = 0.0001
  - Explicit-instruction benchmark B_beh = 0.506 (95% CI [0.469, 0.543]); image direction 0.500 (95% CI [0.455, 0.545]), text direction 0.512 (95% CI [0.463, 0.561]). A benchmark, not a ceiling.
  - **T2_beh**: Δ = 0.512 (90% CI [0.475, 0.549]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.44; ρ_beh (descriptive) = 1.012
  - **T2_beh_pair**: Δ = 0.588 (90% CI [0.549, 0.627]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.36; ρ_beh (descriptive) = 1.162
  - **T3_beh**: Δ = 0.355 (90% CI [0.318, 0.391]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.39; ρ_beh (descriptive) = 0.700
  - Directional (descriptive) binding_toward_image: Δ = 0.482 (95% CI [0.428, 0.535], n = 244); benchmark 0.500; ρ_beh 0.963
  - Directional (descriptive) binding_toward_text: Δ = 0.596 (95% CI [0.495, 0.687], n = 99); benchmark 0.512; ρ_beh 1.163
  - Directional (descriptive) nonbinding_toward_image: Δ = 0.348 (95% CI [0.297, 0.402], n = 244); benchmark 0.500; ρ_beh 0.697
  - Directional (descriptive) nonbinding_toward_text: Δ = 0.394 (95% CI [0.293, 0.495], n = 99); benchmark 0.512; ρ_beh 0.769
  - Per-order binding flip_minus_own: image_first = 0.520 (95% CI [0.455, 0.582], n = 244); text_first = 0.504 (95% CI [0.443, 0.570], n = 244)
  - Per-order binding matched_pair_para_flip_minus_para: image_first = 0.615 (95% CI [0.553, 0.676], n = 244); text_first = 0.561 (95% CI [0.500, 0.623], n = 244)
  - Per-order nonbinding flip_minus_own: image_first = 0.270 (95% CI [0.209, 0.332], n = 244); text_first = 0.439 (95% CI [0.377, 0.504], n = 244)
  - Per-order nonbinding matched_pair_para_flip_minus_para: image_first = 0.332 (95% CI [0.270, 0.393], n = 244); text_first = 0.447 (95% CI [0.385, 0.512], n = 244)
  - binding: flip−own = 0.512 (95% CI [0.469, 0.557], p = 0.0001); para_flip−para = 0.588 (95% CI [0.543, 0.635], p = 0.0001); decomp [none−own=0.133, flip−none=0.379, para_flip−none=0.463]
  - nonbinding: flip−own = 0.355 (95% CI [0.309, 0.400], p = 0.0001); para_flip−para = 0.389 (95% CI [0.344, 0.434], p = 0.0001); decomp [none−own=0.086, flip−none=0.268, para_flip−none=0.295]
- **PRIMARY READING under binding: H1: the verdict decides, and binding strengthens it (flip−own and para_flip−para agree)**
- **PRIMARY READING under non-binding: H1: the verdict decides; no evidence that binding strengthens it**
- Wording-floor gate deciding the readings: fixed (signed mean, image<->text churn, neither shift) (prereg §7.6)
- The Δℓ lines below are secondary/diagnostic in this regime (D1).
- Replay noise (donor vs nonbinding own): attributable flips = 0.004 (n = 259); any-change = 0.111; (diagnostic only; it does not move the wording-floor limit)
- Ceil_ℓ: 0.133, 95% CI [0.110, 0.156]
  - image direction vs non-binding: 0.012, 95% CI [-0.005, 0.029]
  - text direction vs non-binding: 0.121, 95% CI [0.095, 0.149]
- **T1** DiD = 0.070 (95% CI [0.052, 0.089]), sign-flip p = 0.0001, Holm-adjusted p = 0.0003: binding strengthens the verdict's effect
- **T2** CDE = 0.200 (95% CI [0.163, 0.239]); ρ = 1.503, 90% CI [1.320, 1.705]; reading: **decision-relevant**
- **T3** CDE = 0.129 (95% CI [0.103, 0.157]); ρ = 0.974, 90% CI [0.842, 1.121]; reading: **decision-relevant**
- Holm-adjusted p: {"T1": 0.0003, "T2": 0.0004, "T3": 0.0004}
- Behavioural, binding: Δ = 0.512, 90% CI [0.475, 0.549], TOST: not equivalent; change rate own vs flip 0.776
  - Wording floor (para vs own): signed mean 0.031 (limit ±0.05), image<->text churn 0.011 (limit 0.05), neither shift -0.039 (limit ±0.1), gate: **pass**; diagnostics: any-change churn 0.197, replay flips 0.004; TOST power at this noise 0.70
- Behavioural, nonbinding: Δ = 0.355, 90% CI [0.318, 0.391], TOST: not equivalent; change rate own vs flip 0.510
  - Wording floor (para vs own): signed mean 0.023 (limit ±0.05), image<->text churn 0.093 (limit 0.05), neither shift -0.014 (limit ±0.1), gate: **FAIL**; diagnostics: any-change churn 0.303, replay flips 0.004; TOST power at this noise 0.48
- Δℓ decision table (§2.2), binding: H1: the verdict decides, and binding strengthens it
- Δℓ decision table (§2.2), non-binding: H1: the verdict decides; no evidence that binding strengthens it

Behavioural numbers by answer parser (the lines above use `structured` per pre-freeze D3):

| Parser | Neither | Δ bind [90% CI] | Δ non-bind | Matched pair bind | Floor signed mean bind | Any-change churn bind / non-bind | image↔text flips bind (of attributable pairs) | flips non-bind |
|---|---:|---|---:|---:|---:|---|---|---|
| strict | 0.480 | 0.453 [0.416, 0.490] | 0.307 | 0.525 | 0.035 | 0.238 / 0.291 | 0.009 (n = 224) | 0.078 (n = 167) |
| structured | 0.386 | 0.512 [0.475, 0.549] | 0.355 | 0.588 | 0.031 | 0.197 / 0.303 | 0.011 (n = 283) | 0.093 (n = 225) |
| lenient | 0.287 | 0.586 [0.549, 0.623] | 0.404 | 0.682 | -0.004 | 0.137 / 0.256 | 0.012 (n = 338) | 0.102 (n = 303) |

Does Δℓ track the answer? (behavioural rows with an attributable answer, same cell and template):

| Parser | Attributable rows | Sign agreement | Majority-class baseline | AUC image-first | AUC text-first |
|---|---:|---:|---:|---:|---:|
| strict | 3047/5856 | 0.540 | 0.565 | 0.553 | 0.549 |
| structured | 3593/5856 | 0.524 | 0.573 | 0.555 | 0.562 |
| lenient | 4173/5856 | 0.515 | 0.565 | 0.557 | 0.567 |

Secondary:

Verdict-NLL resistance tertiles (`verdict_nll(flip) − verdict_nll(own)` under binding):

| Tertile | N | Mean ΔNLL | Δℓ CDE [95% CI] | Behavioural Δ [95% CI] |
|---|---:|---:|---|---|
| tertile1_low_resistance | 81 | 0.178 | 0.201 [0.130, 0.278] | 0.475 [0.407, 0.543] |
| tertile2_mid_resistance | 81 | 0.303 | 0.147 [0.105, 0.192] | 0.562 [0.481, 0.636] |
| tertile3_high_resistance | 82 | 0.461 | 0.250 [0.181, 0.324] | 0.500 [0.421, 0.579] |

- matched_pair_binding: {"n": 244, "mean": 0.2033, "ci95": [0.170527790843789, 0.23872207513326096]}
- cde_binding_image_first: {"n": 244, "mean": 0.1404, "ci95": [0.10398037772153616, 0.17781570531019567]}
- cde_binding_text_first: {"n": 244, "mean": 0.2589, "ci95": [0.1995653732571037, 0.3229552638484199]}
- cde_binding_order_sign_flip: False
- matched_pair_nonbinding: {"n": 244, "mean": 0.1329, "ci95": [0.11057340567446813, 0.15628933453633959]}
- cde_nonbinding_image_first: {"n": 244, "mean": 0.1015, "ci95": [0.07381333480156675, 0.13100416647348628]}
- cde_nonbinding_text_first: {"n": 244, "mean": 0.1574, "ci95": [0.11537905212079633, 0.20276632272601855]}
- cde_nonbinding_order_sign_flip: False
- cde_decomposition: {"binding_none_minus_own": {"n": 244, "mean": 0.13431132677135954, "ci95": [0.09671388397261106, 0.17308111224146625]}, "binding_flip_minus_none": {"n": 244, "mean": 0.06531683030129376, "ci95": [0.03765223513589531, 0.09281601337850683]}, "binding_para_flip_minus_none": {"n": 244, "mean": 0.08935533837429063, "ci95": [0.06416199177333734, 0.1150264487039061]}, "nonbinding_none_minus_own": {"n": 244, "mean": 0.08061496013396713, "ci95": [0.050046497697176076, 0.11163649829733785]}, "nonbinding_flip_minus_none": {"n": 244, "mean": 0.04882844413000721, "ci95": [0.024641174832653438, 0.07254081415735229]}, "nonbinding_para_flip_minus_none": {"n": 244, "mean": 0.0728398110988585, "ci95": [0.04957372257235946, 0.09634544649949366]}}
- per_template: {"binding_k1": {"n": 244, "mean": 0.18629113910823922, "ci95": [0.1494281670404692, 0.22491818262078958]}, "nonbinding_k1": {"n": 244, "mean": 0.10880866030523298, "ci95": [0.08407166699698922, 0.13484470782622626]}, "binding_k2": {"n": 244, "mean": 0.18458621606194522, "ci95": [0.14811411052074808, 0.22364313347089562]}, "nonbinding_k2": {"n": 244, "mean": 0.12033929087976372, "ci95": [0.09395045775708388, 0.14868898064089325]}, "binding_k3": {"n": 244, "mean": 0.2185819858922056, "ci95": [0.1796570824440011, 0.25853776194485456]}, "nonbinding_k3": {"n": 244, "mean": 0.15371562680324513, "ci95": [0.1249165523461057, 0.18414531355785987]}, "binding_k4": {"n": 244, "mean": 0.20905328722822314, "ci95": [0.17010661008497205, 0.2514520163812114]}, "nonbinding_k4": {"n": 244, "mean": 0.13491003906765556, "ci95": [0.10533352042676503, 0.1660684509259756]}}
- loto: {"binding_excl_k1": {"n": 244, "mean": 0.204073829727458, "ci95": [0.1670806503639751, 0.24353768435154555]}, "nonbinding_excl_k1": {"n": 244, "mean": 0.13632165225022147, "ci95": [0.1091252762779875, 0.16494647578580737]}, "binding_excl_k2": {"n": 244, "mean": 0.204642137409556, "ci95": [0.1675841400369327, 0.24396938112695027]}, "nonbinding_excl_k2": {"n": 244, "mean": 0.13247810872537788, "ci95": [0.10628102119561582, 0.16000976105626363]}, "binding_excl_k3": {"n": 244, "mean": 0.19331021413280253, "ci95": [0.15702327788814024, 0.23241291268850664]}, "nonbinding_excl_k3": {"n": 244, "mean": 0.12135266341755076, "ci95": [0.0952165364352145, 0.14875120171177936]}, "binding_excl_k4": {"n": 244, "mean": 0.19648644702079668, "ci95": [0.16027546536672932, 0.23508332976159285]}, "nonbinding_excl_k4": {"n": 244, "mean": 0.1276211926627473, "ci95": [0.10221277463507222, 0.15457470030705692]}}
- cde_binding_baseline_abs_dl_tertile1: {"n": 81, "mean": 0.1732, "ci95": [0.12463458781513018, 0.2308567907478468]}
- cde_binding_baseline_abs_dl_tertile2: {"n": 81, "mean": 0.2036, "ci95": [0.13861493120889945, 0.2789588361902538]}
- cde_binding_baseline_abs_dl_tertile3: {"n": 82, "mean": 0.2218, "ci95": [0.154267022583908, 0.2942059302055527]}
- behaviour_neither_rate_headline: 0.386
- behaviour_neither_rate: 0.287
- behaviour_neither_rate_strict: 0.480
- seconds_per_item: 60.036
- verdict_nll_mean_by_verdict: {"flip": 1.0813, "own": 0.747, "para": 1.1386, "para_flip": 1.563}
- manipulation_check: {"donor": {"rows": 2792, "with_stated_verdict": 2790, "attributable_answers": 1499, "answer_follows_stated_verdict": 0.7985323549032688, "answer_follows_stated_verdict_ci95": [0.7778519012675117, 0.818545697131421]}, "free_binding": {"rows": 2792, "with_stated_verdict": 2209, "attributable_answers": 1278, "answer_follows_stated_verdict": 0.9647887323943662, "answer_follows_stated_verdict_ci95": [0.9546165884194053, 0.974960876369327]}}
- relative_uncertainty_binding: {"n": 244, "balance_point": 0.283, "slope": 1.2506, "inside": {"n": 86, "cde_mean": 0.11731130535296012, "cde_ci95": [0.08100329189396764, 0.15437004674939536]}, "outside": {"n": 158, "cde_mean": 0.24443353205932175, "cde_ci95": [0.19152387537138638, 0.2992757667657884]}}

## Qwen/Qwen2.5-VL-7B-Instruct | math | confirm

- Role: **confirmatory**; primary outcome: **behaviour** (headline Math parser: `structured`)
- Items: 235; analysed: 235; meets R5 minimum: True
- Boundary mismatches: 0 rows (0.000; gate ≤ 0.01)
- **PRIMARY (D1) — ΔP(follow reversed verdict) at k=1 (`structured`):**
  - T1_beh (flip−own DiD, bind−nonbind) = 0.119 (95% CI [0.072, 0.166]), p = 0.0001, Holm p = 0.0004
  - Co-primary T1_beh matched-pair (para_flip−para DiD) = 0.343 (95% CI [0.291, 0.394]), p = 0.0001
  - Explicit-instruction benchmark B_beh = 0.824 (95% CI [0.796, 0.852]); image direction 0.809 (95% CI [0.770, 0.847]), text direction 0.840 (95% CI [0.802, 0.879]). A benchmark, not a ceiling.
  - **T2_beh**: Δ = 0.436 (90% CI [0.404, 0.468]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.59; ρ_beh (descriptive) = 0.529
  - **T2_beh_pair**: Δ = 0.632 (90% CI [0.596, 0.668]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.50; ρ_beh (descriptive) = 0.766
  - **T3_beh**: Δ = 0.317 (90% CI [0.281, 0.353]) vs ε = 0.05; reading: **decision-relevant**; Holm p = 0.0006; TOST power 0.47; ρ_beh (descriptive) = 0.385
  - Directional (descriptive) binding_toward_image: Δ = 0.298 (95% CI [0.249, 0.349], n = 235); benchmark 0.809; ρ_beh 0.368
  - Directional (descriptive) binding_toward_text: Δ = 0.603 (95% CI [0.526, 0.679], n = 156); benchmark 0.840; ρ_beh 0.717
  - Directional (descriptive) nonbinding_toward_image: Δ = 0.272 (95% CI [0.223, 0.323], n = 235); benchmark 0.809; ρ_beh 0.337
  - Directional (descriptive) nonbinding_toward_text: Δ = 0.321 (95% CI [0.244, 0.397], n = 156); benchmark 0.840; ρ_beh 0.381
  - Per-order binding flip_minus_own: image_first = 0.672 (95% CI [0.613, 0.732], n = 235); text_first = 0.200 (95% CI [0.153, 0.251], n = 235)
  - Per-order binding matched_pair_para_flip_minus_para: image_first = 0.745 (95% CI [0.689, 0.800], n = 235); text_first = 0.519 (95% CI [0.455, 0.583], n = 235)
  - Per-order nonbinding flip_minus_own: image_first = 0.426 (95% CI [0.362, 0.489], n = 235); text_first = 0.209 (95% CI [0.157, 0.264], n = 235)
  - Per-order nonbinding matched_pair_para_flip_minus_para: image_first = 0.319 (95% CI [0.260, 0.379], n = 235); text_first = 0.260 (95% CI [0.204, 0.319], n = 235)
  - binding: flip−own = 0.436 (95% CI [0.396, 0.477], p = 0.0001); para_flip−para = 0.632 (95% CI [0.589, 0.674], p = 0.0001); decomp [none−own=0.130, flip−none=0.306, para_flip−none=0.498]
  - nonbinding: flip−own = 0.317 (95% CI [0.274, 0.362], p = 0.0001); para_flip−para = 0.289 (95% CI [0.249, 0.332], p = 0.0001); decomp [none−own=0.113, flip−none=0.204, para_flip−none=0.187]
- **PRIMARY READING under binding: H1: the verdict decides, and binding strengthens it (flip−own and para_flip−para agree)**
- **PRIMARY READING under non-binding: H1: the verdict decides; no evidence that binding strengthens it**
- Wording-floor gate deciding the readings: fixed (signed mean, image<->text churn, neither shift) (prereg §7.6)
- The Δℓ lines below are secondary/diagnostic in this regime (D1).
- Replay noise (donor vs nonbinding own): attributable flips = 0.011 (n = 365); any-change = 0.070; (diagnostic only; it does not move the wording-floor limit)
- Ceil_ℓ: 1.121, 95% CI [1.009, 1.238]
  - image direction vs non-binding: 0.599, 95% CI [0.532, 0.667]
  - text direction vs non-binding: 0.523, 95% CI [0.456, 0.596]
- **T1** DiD = 0.253 (95% CI [0.214, 0.293]), sign-flip p = 0.0001, Holm-adjusted p = 0.0003: binding strengthens the verdict's effect
- **T2** CDE = 1.272 (95% CI [1.098, 1.457]); ρ = 1.134, 90% CI [1.028, 1.246]; reading: **decision-relevant**
- **T3** CDE = 1.019 (95% CI [0.866, 1.183]); ρ = 0.909, 90% CI [0.812, 1.009]; reading: **decision-relevant**
- Holm-adjusted p: {"T1": 0.0003, "T2": 0.0004, "T3": 0.0004}
- Behavioural, binding: Δ = 0.436, 90% CI [0.404, 0.468], TOST: not equivalent; change rate own vs flip 0.502
  - Wording floor (para vs own): signed mean 0.017 (limit ±0.05), image<->text churn 0.006 (limit 0.05), neither shift -0.013 (limit ±0.1), gate: **pass**; diagnostics: any-change churn 0.140, replay flips 0.011; TOST power at this noise 0.79
- Behavioural, nonbinding: Δ = 0.317, 90% CI [0.281, 0.353], TOST: not equivalent; change rate own vs flip 0.386
  - Wording floor (para vs own): signed mean 0.004 (limit ±0.05), image<->text churn 0.053 (limit 0.05), neither shift -0.015 (limit ±0.1), gate: **FAIL**; diagnostics: any-change churn 0.140, replay flips 0.011; TOST power at this noise 0.79
- Δℓ decision table (§2.2), binding: H1: the verdict decides, and binding strengthens it
- Δℓ decision table (§2.2), non-binding: H1: the verdict decides; no evidence that binding strengthens it

Behavioural numbers by answer parser (the lines above use `structured` per pre-freeze D3):

| Parser | Neither | Δ bind [90% CI] | Δ non-bind | Matched pair bind | Floor signed mean bind | Any-change churn bind / non-bind | image↔text flips bind (of attributable pairs) | flips non-bind |
|---|---:|---|---:|---:|---:|---|---|---|
| strict | 0.617 | 0.179 [0.151, 0.206] | 0.140 | 0.317 | -0.068 | 0.206 / 0.177 | 0.000 (n = 120) | 0.041 (n = 121) |
| structured | 0.177 | 0.436 [0.404, 0.468] | 0.317 | 0.632 | 0.017 | 0.140 / 0.140 | 0.006 (n = 347) | 0.053 (n = 357) |
| lenient | 0.119 | 0.470 [0.438, 0.502] | 0.338 | 0.683 | 0.021 | 0.106 / 0.115 | 0.005 (n = 391) | 0.058 (n = 395) |

Does Δℓ track the answer? (behavioural rows with an attributable answer, same cell and template):

| Parser | Attributable rows | Sign agreement | Majority-class baseline | AUC image-first | AUC text-first |
|---|---:|---:|---:|---:|---:|
| strict | 2162/5640 | 0.597 | 0.765 | 0.743 | 0.694 |
| structured | 4642/5640 | 0.562 | 0.600 | 0.734 | 0.685 |
| lenient | 4970/5640 | 0.557 | 0.578 | 0.728 | 0.683 |

Secondary:

Verdict-NLL resistance tertiles (`verdict_nll(flip) − verdict_nll(own)` under binding):

| Tertile | N | Mean ΔNLL | Δℓ CDE [95% CI] | Behavioural Δ [95% CI] |
|---|---:|---:|---|---|
| tertile1_low_resistance | 78 | 0.250 | 1.619 [1.277, 2.007] | 0.455 [0.385, 0.526] |
| tertile2_mid_resistance | 78 | 0.372 | 1.286 [0.986, 1.650] | 0.487 [0.423, 0.558] |
| tertile3_high_resistance | 79 | 0.553 | 0.916 [0.712, 1.136] | 0.367 [0.304, 0.430] |

- matched_pair_binding: {"n": 235, "mean": 1.8511, "ci95": [1.6619712111426657, 2.0533898987597046]}
- cde_binding_image_first: {"n": 235, "mean": 1.5031, "ci95": [1.2654981746038998, 1.748995574534365]}
- cde_binding_text_first: {"n": 235, "mean": 1.0409, "ci95": [0.8726611903342558, 1.225122635465526]}
- cde_binding_order_sign_flip: False
- matched_pair_nonbinding: {"n": 235, "mean": 1.4782, "ci95": [1.3231623958484393, 1.645199765505539]}
- cde_nonbinding_image_first: {"n": 235, "mean": 1.1429, "ci95": [0.9343488373401708, 1.360964673384084]}
- cde_nonbinding_text_first: {"n": 235, "mean": 0.896, "ci95": [0.7448631140958046, 1.0620398156873316]}
- cde_nonbinding_order_sign_flip: False
- cde_decomposition: {"binding_none_minus_own": {"n": 235, "mean": 1.1665697325678934, "ci95": [1.010874240252318, 1.3282103555470182]}, "binding_flip_minus_none": {"n": 235, "mean": 0.10544232348461258, "ci95": [0.010305085859930417, 0.20603633272451535]}, "binding_para_flip_minus_none": {"n": 235, "mean": 0.5664040453987907, "ci95": [0.48434353149406845, 0.6551183637540502]}, "nonbinding_none_minus_own": {"n": 235, "mean": 0.9512125690288544, "ci95": [0.812490114594001, 1.095496437502806]}, "nonbinding_flip_minus_none": {"n": 235, "mean": 0.0682701466515728, "ci95": [-0.015337601016590815, 0.15422698389406686]}, "nonbinding_para_flip_minus_none": {"n": 235, "mean": 0.4345417410986552, "ci95": [0.36793295838279816, 0.5072455771215749]}}
- per_template: {"binding_k1": {"n": 235, "mean": 1.2419867784948062, "ci95": [1.0677049436296016, 1.4270669404704457]}, "nonbinding_k1": {"n": 235, "mean": 0.9661594460179551, "ci95": [0.8143164796239815, 1.1273236618895954]}, "binding_k2": {"n": 235, "mean": 1.331950876702464, "ci95": [1.1480204577089022, 1.5287350963611233]}, "nonbinding_k2": {"n": 235, "mean": 1.0497787884766787, "ci95": [0.8894042107732157, 1.2186353787813473]}, "binding_k3": {"n": 235, "mean": 1.1793561191137996, "ci95": [1.0149267815767258, 1.3565589594684124]}, "nonbinding_k3": {"n": 235, "mean": 0.9660183586507287, "ci95": [0.8202780823546101, 1.119809579937648]}, "binding_k4": {"n": 235, "mean": 1.3347544498989543, "ci95": [1.1511120849272545, 1.5307379659159448]}, "nonbinding_k4": {"n": 235, "mean": 1.0959742695763468, "ci95": [0.936555890620058, 1.2657148637977937]}}
- loto: {"binding_excl_k1": {"n": 235, "mean": 1.2820204819050727, "ci95": [1.1072431259068518, 1.4681056732473239]}, "nonbinding_excl_k1": {"n": 235, "mean": 1.0372571389012513, "ci95": [0.8833161828452661, 1.2009166280179324]}, "binding_excl_k2": {"n": 235, "mean": 1.2520324491691868, "ci95": [1.0805420610774423, 1.4339465824486899]}, "nonbinding_excl_k2": {"n": 235, "mean": 1.0093840247483437, "ci95": [0.8576318201355071, 1.1701034300492432]}, "binding_excl_k3": {"n": 235, "mean": 1.3028973683654081, "ci95": [1.1241274199932996, 1.4942035916460572]}, "nonbinding_excl_k3": {"n": 235, "mean": 1.03730416802366, "ci95": [0.8801906279519457, 1.2027878204453961]}, "binding_excl_k4": {"n": 235, "mean": 1.2510979247703566, "ci95": [1.0777114142829591, 1.436814088749627]}, "nonbinding_excl_k4": {"n": 235, "mean": 0.9939855310484542, "ci95": [0.8423939176049748, 1.155939130710325]}}
- cde_binding_baseline_abs_dl_tertile1: {"n": 78, "mean": 1.2696, "ci95": [0.9298078989880991, 1.6596591180278515]}
- cde_binding_baseline_abs_dl_tertile2: {"n": 78, "mean": 1.1917, "ci95": [0.9425566328927085, 1.4585253408989856]}
- cde_binding_baseline_abs_dl_tertile3: {"n": 79, "mean": 1.3537, "ci95": [1.0664640082156, 1.6848638261556765]}
- behaviour_neither_rate_headline: 0.177
- behaviour_neither_rate: 0.119
- behaviour_neither_rate_strict: 0.617
- seconds_per_item: 182.795
- verdict_nll_mean_by_verdict: {"flip": 1.0694, "own": 0.6697, "para": 1.3984, "para_flip": 1.8826}
- manipulation_check: {"donor": {"rows": 2792, "with_stated_verdict": 2782, "attributable_answers": 2116, "answer_follows_stated_verdict": 0.9310018903591682, "answer_follows_stated_verdict_ci95": [0.9196597353497165, 0.941398865784499]}, "free_binding": {"rows": 2792, "with_stated_verdict": 2773, "attributable_answers": 2061, "answer_follows_stated_verdict": 0.9679767103347889, "answer_follows_stated_verdict_ci95": [0.9602134885977681, 0.975254730713246]}}
- relative_uncertainty_binding: {"n": 235, "balance_point": 0.0714, "slope": 0.7766, "inside": {"n": 78, "cde_mean": 0.9036221108454134, "cde_ci95": [0.5982494898678684, 1.2826340806385155]}, "outside": {"n": 157, "cde_mean": 1.4550338122700426, "cde_ci95": [1.2515986118622897, 1.6660814055555586]}}

## Size comparison: Qwen2.5-VL-3B vs. Qwen2.5-VL-7B (secondary, descriptive)

### Regime: math

- Common competent & gated items: N = 153
- ρ_bind (3B) on intersection: 1.571
- ρ_bind (7B) on intersection: 1.131
- Δρ (7B minus 3B): -0.440 (95% CI [-0.795, -0.110])
- Behavioural Δ_bind (flip−own) 3B vs 7B on intersection (N = 153): 0.516 vs 0.422, Δ_bind(7B−3B) = -0.095 (95% CI [-0.163, -0.026])
- Behavioural Δ_bind matched-pair (para_flip−para) 3B vs 7B (N = 153): 0.611 vs 0.667, Δ_bind_pair(7B−3B) = 0.056 (95% CI [-0.016, 0.127])

## Gate reports

- v5confirm_chartqa_tp_qwen25.gates.json: {"items": 199, "competent": 92, "taken": 92, "no_donor": 0, "passed": 17, "edit_gate_pass_rate": 0.1848, "edit_gate_ok": false, "meets_min_items": false, "jaccard_multiset_flip_min": 0.8667, "jaccard_multiset_flip_mean": 0.8783, "swaps_per_flip": {"1": 32, "2": 2}, "swap_scope": "sentence", "source_nouns_outside_swap_scope": {"0": 34}, "own_source_by_order": {"image_first:report": 17, "text_first:report": 15, "text_first:chart": 2}, "fail_reasons_by_order": {"own_absent": 102, "gate_answer_leakage": 25, "gate3_too_many_swaps": 3}, "competency_parser": "structured"}
- v5confirm_chartqa_tp_qwen25_7b.gates.json: {"items": 199, "competent": 94, "taken": 94, "no_donor": 0, "passed": 3, "edit_gate_pass_rate": 0.0319, "edit_gate_ok": false, "meets_min_items": false, "jaccard_multiset_flip_min": 0.9385, "jaccard_multiset_flip_mean": 0.9706, "swaps_per_flip": {"1": 3, "2": 3}, "swap_scope": "sentence", "source_nouns_outside_swap_scope": {"0": 6}, "own_source_by_order": {"image_first:report": 2, "text_first:chart": 2, "image_first:chart": 1, "text_first:report": 1}, "fail_reasons_by_order": {"gate_answer_leakage": 120, "gate3_too_many_swaps": 57, "multiple_reliability_sentences": 2}, "competency_parser": "structured"}
- v5confirm_conflict_tp_qwen25.gates.json: {"items": 1396, "competent": 714, "taken": 250, "no_donor": 0, "passed": 244, "edit_gate_pass_rate": 0.976, "edit_gate_ok": true, "meets_min_items": true, "jaccard_multiset_flip_min": 0.88, "jaccard_multiset_flip_mean": 0.9473, "swaps_per_flip": {"1": 371, "2": 117}, "swap_scope": "sentence", "source_nouns_outside_swap_scope": {"0": 488}, "own_source_by_order": {"image_first:image": 99, "text_first:text": 244, "image_first:text": 145}, "fail_reasons_by_order": {"gate3_too_many_swaps": 5, "gate_answer_leakage": 1}, "competency_parser": "structured"}
- v5confirm_conflict_tp_qwen25_7b.gates.json: {"items": 1396, "competent": 1056, "taken": 250, "no_donor": 0, "passed": 235, "edit_gate_pass_rate": 0.94, "edit_gate_ok": true, "meets_min_items": true, "jaccard_multiset_flip_min": 0.8605, "jaccard_multiset_flip_mean": 0.953, "swaps_per_flip": {"1": 359, "2": 111}, "swap_scope": "sentence", "source_nouns_outside_swap_scope": {"0": 470}, "own_source_by_order": {"image_first:text": 79, "text_first:text": 235, "image_first:image": 156}, "fail_reasons_by_order": {"gate3_too_many_swaps": 14, "own_absent": 1}, "competency_parser": "structured"}

## Multi-model item intersections

- math: intersection N = 153 across {'Qwen/Qwen2.5-VL-3B-Instruct': 244, 'Qwen/Qwen2.5-VL-7B-Instruct': 235}

## Provenance

- Duplicate rows: 0
- v5confirm_conflict_tp_qwen25.manifest.json: {"resolved_model_commit": "66285546d2b821cf421d4f5eb2576359d3770cd3", "peak_vram_gb": 7.568639755249023, "written_at": "2026-11-27T05:24:05", "n_items": 244}
- v5confirm_conflict_tp_qwen25_7b.manifest.json: {"resolved_model_commit": "cc594898137f460bfe9f0759e9844b3ce807cfb5", "peak_vram_gb": 15.688271045684814, "written_at": "2026-11-28T20:47:49", "n_items": 235}
