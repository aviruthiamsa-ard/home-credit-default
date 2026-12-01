# Home Credit Default Risk: my first credit scoring model

Hi, and thanks for opening my project! This is my first end-to-end modelling project, built on the public Home Credit data from Kaggle (nothing confidential).

**Please set your expectations kindly.** Some of my code is a bit unconventional, and a few notebooks are scratch work. That's where the learning happened. I built this with AI assistance for explanations, hints and some code, and I wrote, debugged and can explain the core pieces myself (the WoE function, the KS and lift tables, the train-only cleaning rules).

## Problem

This model supports a lender's underwriting team. For each applicant it outputs a predicted probability of payment difficulties (PD), and the underwriter uses that as an opinion alongside their own judgement to rank applicants and decide approve, decline or review. It doesn't set the interest rate or the loan amount.

`TARGET = 1` means the client was late on at least one early instalment (the dataset doesn't state the exact cut-off). That's early lateness, not a write-off.

Only about 8 in 100 applicants are bad, so accuracy alone is misleading: predicting "fine" for everyone scores about 92% and catches nobody. Decisions are made client by client, so we need a score that says how risky each client is, and we judge it with AUC and KS.

## Data and split

I'm using the public Home Credit `application_train` table: 307,511 applicants, about 8.07% flagged as having payment difficulties. Kaggle's own test file hides the answers, so I can't score on it. Instead I split the training table 80/20 into 246,008 train and 61,503 validation rows.

The split is **stratified on `TARGET`**, so both parts keep the same ~8% bad rate. I locked the seed at 33 (my lucky number) for the split, the cross-validation and LightGBM, so the results are repeatable.

There's no real date column (the `DAYS_*` fields count back from each applicant's own application day), so I couldn't do an out-of-time split. That means I can't tell how the model copes with future applicants.

## Method

- **Flag first, fill after.** Fake or blank values get a 1/0 flag *before* anything is filled, so the information survives. For example, `DAYS_EMPLOYED = 365243` (about 1,000 years) is a placeholder, and those applicants are actually safer (5.4% bad vs 8.7%).
- **Train only.** Fill values, band edges and WoE are learned on train, then applied to both, so validation behaves like unseen applicants.
- **WoE scorecard.** Each variable is cut into bands and each band gets a WoE (how risky it is versus everyone), then logistic regression adds them up. Four variables: `DAYS_EMPLOYED` and `EXT_SOURCE_1/2/3`. Age added nothing once these were in, so I dropped it.
- **LightGBM challenger.** Trees find their own cut-points, so no WoE: raw numeric columns only, checked with 5-fold CV on train.

## Results (validation set)

| Model | AUC | Gini | KS |
|---|---|---|---|
| Naive (same score for everyone) | 0.500 | 0 | 0 |
| WoE scorecard (4 variables) | 0.718 | 0.437 | 0.325 |
| LightGBM (numeric columns) | 0.750 | 0.50 | 0.372 |

- LightGBM 5-fold CV: mean 0.752, std 0.004, so the score is stable. Train AUC 0.81 vs validation 0.75: mild overfitting.
- Both models are well calibrated: predicted PD matches the real bad rate in every decile.
- Scorecard at a 10% PD cut-off: about 72% approved, 4.9% bad (vs 8.07% overall).

## Limitations

- No out-of-time split, so I can't say how it copes with future applicants.
- The `EXT_SOURCE` scores have undocumented origin and timing. If they're updated after the loan, they could leak.
- Only the application table: bureau and previous-application tables aren't used.
- Text columns aren't used in LightGBM, there's no tuning, and no SHAP or PSI yet.

## Next steps

Text columns in LightGBM, bureau tables, tuning, SHAP, PSI, and a business cut-off with expected loss.

## How to run

1. Download `application_train.csv` from the Kaggle Home Credit Default Risk competition into `data/raw/`.
2. Run `notebooks/00_load_data.ipynb` once (builds the SQLite database).
3. `pip install -r requirements.txt`, then run `notebooks/10_credit_scoring_v1.ipynb` top to bottom.

The data isn't in this repo; it's Kaggle's public data. 