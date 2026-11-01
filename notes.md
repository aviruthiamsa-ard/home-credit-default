# Project notes

## Business question
Who uses the model?
- Underwriting
What decision does its output feed?
- Customer Acceptance
What does a wrong call cost in each direction: approving someone who then defaults, versus declining someone who would have repaid?
- Directly impart the profit and loss
Which of those two mistakes do you think costs the lender more, and why?
- approving someone who then defaults since declining someone would just the opportunity cost but approving someone who then defaults has higher risk and more unpredictable whether it's the full amount or just partly.

## Target definition
- 1 = client had payment difficulties: late by more than X days on at least one of the first Y instalments of the loan (in the sample)
- 0 = all other cases
- Note: the dataset doesn't state the actual values of X and Y, so I can't say exactly how late counts
- This is an early-lateness flag, not a final write-off, so it's not the same as a "real" default where the lender gives up on being repaid

## Predictions (written BEFORE running anything)
- Bad rate: out of 100 applicants, a fewer than 10  flagged as having payment difficulties in my poinion
- DAYS_EMPLOYED: negative and the more negative is, the lower chance of default in my opinion.
- Row count:
- commit vs push: commit is save it push is pushing to the repo
- 20 columns are empty
- Placeholder (DAYS_EMPLOYED = 365243) rows are about 18% of all applicants and have a bad rate of about 5.4%, versus 8.07% overall.
    - Prediction: the bad rate for everyone else (DAYS_EMPLOYED != 365243) will be ABOVE 8.07%, because the overall is 8.07% so the rest should be higher than 5.4%.

## Findings log
- Placeholder rows: 55,374 (18.0%), bad rate 5.4%
- Everyone else: 252,137 rows, bad rate 8.66%
- 202,929 of 307,511 rows are NA for OWN_CAR_AGE
- 202,924 of those have FLAG_OWN_CAR = N, so the NA just means "no car", not missing data
- only 5 rows own a car but have no age, so they're the real gaps
- so the NA is sensible here; keep a "no car" signal and don't fill those rows with the average
- the 5 rows barely matter, so I'd fill them with the median (car ages are skewed) and note it