# Model card: Home Credit scoring v2

## Purpose
Decision support for a lender's underwriting team: ranks applicants by predicted probability of payment difficulties (PD). It supports an underwriter, who makes the call.

## Not for
- Fully automated approve/decline decisions
- Use on a population very different from the Home Credit data, without re-checking
- Reading the drivers as causes (SHAP shows what the model leaned on, not why people default)

## Data
- Public Home Credit `application_train` (Kaggle): 307,511 applicants, 8.07% with `TARGET = 1`, plus the `bureau` table (1.7M past credits, 305,811 applicants) aggregated with SQL.
- `TARGET = 1`: late on at least one early instalment (exact cut-off not stated). Not a write-off.
- Split 80/20 stratified, seed 33: 246,008 train / 61,503 holdout. The holdout rows are the v1 "validation" rows, so v1 models were scored on them. All v2 choices used 5-fold CV inside train, and the final v2 model was scored on the holdout once.
- No time column, so no out-of-time split.

## Models
| | Inputs | Method | Status |
|---|---|---|---|
| v1 scorecard | `DAYS_EMPLOYED`, `EXT_SOURCE_1/2/3` as WoE | Logistic regression | baseline |
| v1 LightGBM | 90 raw numeric columns | LightGBM | baseline |
| **v2 LightGBM (final)** | 127 features: application (text as categories), 21 bureau features + `has_bureau`; **gender excluded** | LightGBM, 7 leaves, min 10,000 rows per leaf, 300 trees, lr 0.05, 30% columns per tree | **final** |
| MLP challenger | same inputs, text columns as embeddings; logged, clipped and scaled numbers | PyTorch, 128 → 64 → 1 | CV only, untuned |

## Performance
| | AUC | Gini | KS |
|---|---|---|---|
| v1 scorecard (v1 validation rows) | 0.718 | 0.437 | 0.325 |
| v1 LightGBM (v1 validation rows) | 0.750 | 0.50 | 0.372 |
| **v2 LightGBM, 5-fold CV on train** | **0.7605 ± 0.0026** | 0.521 | n/a |
| **v2 LightGBM, holdout (scored once)** | **0.7577** | **0.515** | **0.388** |
| MLP challenger, 5-fold CV | 0.7549 ± 0.0037 | 0.510 | n/a |

- Holdout is 0.0028 below CV (about one fold-std): no sign of over-tuning. LightGBM beat the MLP in all 5 folds.
- **Calibration (holdout):** average predicted PD 8.04% vs actual 8.07%. Deciles within about 1.3 points; slightly optimistic at the riskiest end.
- **Stability (PSI, train vs holdout):** all below 0.001 for the score and the 10 top features. This is a random split, so it shows the method works, not that real-world drift is absent.

## Checks done
- **Drop test:** without the three `EXT_SOURCE` scores, CV AUC falls from 0.7605 to 0.7214 (same size in all 5 folds), so the model depends heavily on those outside scores.
- **What-if test:** raising `EXT_SOURCE_2` by 0.1 for 1,000 applicants made 91% safer and none riskier.
- **Fairness audit (holdout, gender used only for checking):** actual bad rate M 10.1% vs F 7.0%; predicted 9.4% vs 7.4%; calibration gaps -0.7 and +0.3 points; AUC 0.750 vs 0.756 (within noise). Gender is excluded as an input; proxies still carry about two-thirds of the real gap.

## Limitations and risks
- No out-of-time test; performance on future applicants unknown.
- Dependence on `EXT_SOURCE` scores of undocumented origin and timing (possible leakage; vendor risk).
- Labels exist only for applicants who were approved, so rejected applicants are missing (selection bias). No reject inference done.
- Only the application and bureau tables; the other Home Credit tables are unused.
- The bad rate is early lateness, not loss, so no expected-loss claims.
- Gender excluded as a direct input only; fairness checked for gender and not for age or other groups.
- Calibration slightly optimistic at the riskiest end.

## Monitoring (proposed, not implemented)
Monthly: PSI on the score and top features; missing rate of the `EXT_SOURCE` and bureau feeds; calibration by decile. Thresholds: under 0.1 fine, 0.1 to 0.25 review, over 0.25 act. 

## Version
v2, Dec 2026. Author: Aviruth Iamsa-ard