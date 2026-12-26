# Home Credit Default Risk: my first credit scoring model

Hi, and thanks for opening my project! This is my first end-to-end modelling project, built on the public Home Credit data from Kaggle (nothing confidential).

**Please set your expectations kindly.** Some of my code is a bit unconventional, and a few notebooks are scratch work. That's where the learning happened. I built this with AI assistance for explanations, hints and some code, and I wrote, debugged and can explain the core pieces myself (the WoE function, the KS and lift tables, the train-only cleaning rules).

## Problem

This model supports a lender's underwriting team. For each applicant it outputs a predicted probability of payment difficulties (PD), and the underwriter uses that as an opinion alongside their own judgement to rank applicants and decide approve, decline or review. It doesn't set the interest rate or the loan amount.

`TARGET = 1` means the client was late on at least one early instalment (the dataset doesn't state the exact cut-off). That's early lateness, not a write-off.

Only about 8 in 100 applicants are bad, so accuracy alone is misleading: predicting "fine" for everyone scores about 92% and catches nobody. Decisions are made client by client, so we need a score that says how risky each client is, and we judge it with AUC and KS.

## Data and split

I'm using the public Home Credit `application_train` table: 307,511 applicants, about 8.07% flagged as having payment difficulties. For v2 I also used the `bureau` table (about 1.7 million past credits from other lenders, covering 305,811 applicants) and squashed it to one row per applicant with SQL.

I split the training table 80/20, stratified on `TARGET`: 246,008 train and 61,503 holdout rows, seed 33.

**A note on honesty:** the holdout is the same set of rows I called "validation" in v1, so the v1 models were already scored on it. For v2, every choice (features, settings, dropping gender) was made with 5-fold cross-validation inside the train rows only. I scored the final v2 model on the holdout once. The v1 results did push me towards what to try next (LightGBM, text columns), so I'm saying so up front.

There's no real date column, so I couldn't do an out-of-time split.

## Method

- **Flag first, fill after.** Fake or blank values get a 1/0 flag before anything is filled, so the information survives. For example `DAYS_EMPLOYED = 365243` is a placeholder, and those applicants are actually safer (5.4% bad vs 8.7%).
- **Train only.** Fill values and category lists are learned on train, then applied to the holdout, so it behaves like unseen applicants.
- **Cleaning.** I dropped 28 near-copy building columns (correlation 0.96 or more) and turned the text columns into categories, with blanks as "Unknown".
- **Bureau features (SQL).** 21 columns per applicant (number of credits, active vs closed, debt, overdue, how recent, credit utilisation and more) plus a `has_bureau` flag, because about 14% of applicants have no bureau file. For them I filled the counts with 0 but left the amounts blank, so LightGBM can tell "no bureau history" apart from "has credit and owes nothing". 
- **LightGBM tuned on CV.** I scanned the main settings with 5-fold CV on train only. For each one I found the best score, then picked the simplest setting within about one standard deviation (about 0.003 AUC) of it. That gave 7 leaves, at least 10,000 rows per leaf, 300 trees, learning rate 0.05 and 30% of columns per tree. Checking afterwards, every pick was inside that band.
- **Gender excluded as an input.** Gender is a sensitive attribute, so I removed it to follow the standard practice for credit models. It cost 0.0010 CV AUC, which I accepted. The later fairness check showed proxies (like occupation and employer type) carry part of it: the model still scores men about 2 points riskier without seeing gender. So removing it takes out the direct effect, but not all of the gender effect. I call it "excluded as a direct input", not "gender-neutral".

## Results

| Model | Evaluated on | AUC | Gini | KS |
|---|---|---|---|---|
| Naive (same score for everyone) | | 0.500 | 0 | 0 |
| v1 WoE scorecard (4 variables) | holdout rows (v1) | 0.718 | 0.437 | 0.325 |
| v1 LightGBM (numeric columns) | holdout rows (v1) | 0.750 | 0.50 | 0.372 |
| **v2 LightGBM (127 features)** | 5-fold CV on train | **0.7605 ± 0.0026** | 0.521 | n/a |
| **v2 LightGBM (127 features)** | holdout, scored once | **0.7577** | **0.515** | **0.388** |

Where the CV AUC came from: numeric columns only 0.7516, plus text columns 0.7560, tuning 0.7562, plus bureau features 0.7615, then dropping gender 0.7605.

- The holdout is 0.0028 below the CV, about one fold-std, so I see no sign of over-tuning.
- **Calibration:** the average predicted PD on the holdout is 8.04% against an actual 8.07%. In every decile the prediction is within about 1.3 points of the actual bad rate, slightly optimistic at the riskiest end.

## What else I checked

Beyond the headline score, I tried to break the model a few ways (details in `reports/model_card.md`):

- **Drop test:** without the three `EXT_SOURCE` scores, CV AUC falls from 0.7605 to 0.7214, the same in all 5 folds. The model leans heavily on those outside scores.
- **What-if test:** nudging one input for the same people. Raising `EXT_SOURCE_2` by 0.1 made 91% of 1,000 applicants safer and none riskier.
- **Challenger:** a PyTorch neural net (text columns as embeddings) scored 0.7549 CV vs 0.7605 for LightGBM, which won all 5 folds. The net was untuned, so I call it a baseline, not a verdict.
- **Explainability:** SHAP shows the model leans on the outside scores, goods price, employment length and credit utilisation. It shows what the model used, not why people default.
- **Stability:** PSI between train and holdout is under 0.001 for the score and the top features. That's expected for a random split, so it shows the method works, not that there's no real-world drift.
- **Fairness (gender):** gender isn't an input, but the model still scores men about 2 points riskier than women through proxies, which recovers about two-thirds of the real gap. Calibration is within about 1 point for both groups.

## Limitations

- No out-of-time split, so I can't say how it copes with future applicants.
- The `EXT_SOURCE` scores have undocumented origin and timing (possible leakage), and the model depends on them.
- Labels exist only for applicants who were approved, so rejected applicants are missing. I haven't done any reject inference.
- Only the application and bureau tables. The other Home Credit tables (previous applications, instalments, card balances) are unused, which is probably most of the gap to the Kaggle leaderboard.
- The bad rate is early lateness, not loss, so there are no expected-loss claims.
- Gender is excluded as a direct input only, and I checked fairness for gender but not for age or other groups.
- The holdout was seen in v1 (see the note under Data and split).

## Next steps

- v3: add `previous_application` and instalment payments with SQL, with a **fresh holdout** carved out before looking at any v3 result.
- A business cut-off with expected loss (needs loss and margin assumptions).
- Monotonic constraints and a tuned neural net, as fair comparisons.

## How to run

1. Download `application_train.csv` and `bureau.csv` from the Kaggle Home Credit Default Risk competition into `data/raw/`.
2. `pip install -r requirements.txt` (includes `shap` and `torch`).
3. Run `notebooks/00_load_data.ipynb` once (builds the SQLite database), then `notebooks/30_bureau_feature.ipynb` (builds the bureau features), then `notebooks/20_credit_scoring_v2.ipynb` top to bottom (about a few minutes, includes SHAP, calibration and the MLP). `21_experiment_v2.ipynb` holds the slow tuning scans (about 20 minutes), and `10_credit_scoring_v1.ipynb` is the v1 baseline.

The data isn't in this repo; it's Kaggle's public data. 