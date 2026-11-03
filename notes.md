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
- Time column: none usable. DAYS_* columns (REGISTRATION, EMPLOYED, BIRTH, ID_PUBLISH) are all measured backwards from each applicant's own application date, so there's no shared calendar.
- Consequence: out-of-time split isn't possible with this table. Use a stratified random split instead, and state in the README that this can't test performance on future applicants.
- DAYS_REGISTRATION: min -24,672, max 0, mean -4,986, no placeholder.
## Leakage check
- Asked of every column in application_train: would the lender know this at the moment of applying?
- Result: no column looks like an outcome or a post-application event. TARGET is the only outcome and it's excluded from features.
- WEEKDAY_APPR_PROCESS_START and HOUR_APPR_PROCESS_START: known at application time, so not leaks. They're probably weak features, to check later.
- Revisit for bureau and previous_application tables (extras phase), where timing leaks are more likely.
- EXT_SOURCE_1/2/3: origin and timing undocumented. Assumed application-time. Risks: possible leakage if updated post-loan; availability and stability if the provider changes. Flag as a limitation.
## Split
- 80/20 stratified on TARGET, random_state=33
- Train 246,008 rows (bad rate 0.08073), validation 61,503 rows (0.08073)
- No usable time column, so no out-of-time split. Can't test performance on future applicants (README limitation).