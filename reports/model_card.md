# Model card: Home Credit scoring v1

## Purpose
Decision support for a lender's underwriting team: ranks applicants by predicted probability of payment difficulties (PD).

## Not for
- Fully automated approve/decline decisions (it supports an underwriter; a human makes the call)

## Data
- Public Home Credit `application_train` (Kaggle): 307,511 applicants, 8.07% with `TARGET = 1`
- `TARGET = 1`: late on at least one early instalment (exact cut-off not stated in the data). Not a write-off.
- Split 80/20 stratified, seed 33: 246,008 train / 61,503 validation. No time column, so no out-of-time split.

## Models
| | Inputs | Method |
|---|---|---|
| Scorecard | `DAYS_EMPLOYED` (placeholder as own band), `EXT_SOURCE_1/2/3`, as WoE | Logistic regression |
| Challenger | 90 raw numeric columns | LightGBM, 300 trees, learning rate 0.05 |

## Performance (validation)
| | AUC | Gini | KS | Top-decile lift |
|---|---|---|---|---|
| Scorecard | 0.718 | 0.437 | 0.325 | 2.86 |
| LightGBM | 0.750 | 0.50 | 0.372 | 3.29 |

- LightGBM 5-fold CV: 0.752 ± 0.004. Train AUC 0.81 vs validation 0.75 (mild overfit).
- Calibration: predicted PD within about 1 point of actual in every decile, for both models.
- Scorecard at a 10% cut-off: 72% approved, 4.9% bad (8.07% overall).

## Limitations and risks
- No out-of-time test; performance on future applicants unknown
- `EXT_SOURCE` origin and timing undocumented
- Single table; text columns, tuning, SHAP and PSI not done
- Bad rate here is early lateness, not loss, so no expected-loss claims
- Fairness not assessed (no check across groups such as age or gender)

## Version
v1, Dec 2026. Author: Aviruth Iamsa-ard