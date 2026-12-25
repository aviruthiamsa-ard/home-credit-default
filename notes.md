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
## Findings log (Nov 1-4)

### Placeholder: DAYS_EMPLOYED
- 365243 (about 1,000 years) is a placeholder, not a real value
- 55,374 rows (18.0%) have it
- bad rate 5.4% for placeholder rows vs 8.66% for everyone else (overall 8.07%)
- so the placeholder carries information, don't just delete it
- Decision: create is_placeholder (0/1) FIRST, then replace 365243 with NaN

### Missingness
- 41 of 122 columns are over 50% empty (my guess was 20)
- 36 of them are 12 building facts stored three ways (_AVG, _MODE, _MEDI)
- the other 5: OWN_CAR_AGE, EXT_SOURCE_1, FONDKAPREMONT_MODE, HOUSETYPE_MODE, WALLSMATERIAL_MODE
- OWN_CAR_AGE: 202,924 of the 202,929 blanks are FLAG_OWN_CAR = N, so blank means "no car"
- DAYS_REGISTRATION: min -24,672, max 0, no placeholder

### Split
- 80/20, stratified on TARGET, random_state=33
- train 246,008 rows (bad rate 0.08073), validation 61,503 rows (0.08073)
- no usable time column (DAYS_* are relative to each applicant's own application date), so no out-of-time split. README limitation: can't test on future applicants
- rule: fill values and rules are worked out on train_df only, then applied to valid_df

### Leakage check (first pass)
- asked of each column: would the lender know this at the moment of applying?
- no outcome-like columns found in application_train
- WEEKDAY/HOUR_APPR_PROCESS_START: known at application, not leaks (probably weak features)
- DAYS_LAST_PHONE_CHANGE, AMT_REQ_CREDIT_BUREAU_*: known beforehand
- EXT_SOURCE_1/2/3: origin and timing undocumented, assumed application-time. Risks: leakage if updated after the loan, availability and stability if the provider changes. Limitation.

### Blank vs filled test (train_df only)
| Column | Filled: bad rate (rows) | Blank: bad rate (rows) |
|---|---|---|
| EXT_SOURCE_1 | 7.50% (107,405) | 8.52% (138,603) |
| COMMONAREA_AVG | 6.96% (73,999) | 8.55% (172,009) |
| HOUSETYPE_MODE | 7.02% (122,646) | 9.12% (123,362) |
- blank rows are somewhat riskier in all three, gaps of about 1 to 2 points, counts large enough to trust
- OWN_CAR_AGE (full table): 8.50% blank vs 7.24% filled
- function: filled_vs_blank(df, column) returns filled rate, blank rate, filled count, blank count. Edge case: no blanks gives nan and count 0
### Decisions so far
- Placeholder: flag + NaN (decided)
- EXT_SOURCE_1: keep (blank has a gap too)
- Text columns: earlier said "drop all", evidence says blank carries signal. 
- Building facts: fill + keep missing indicator? Still to test _AVG vs _MEDI correlation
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

## Findings log (Nov 6)

### Correlation check: _AVG vs _MEDI vs _MODE (train_df)
- Wrote correlation_check(data, factor): returns a dict of the 3 pairwise correlations (avg_vs_medi, avg_vs_mode, medi_vs_mode)
- Looped over every stem found with str.contains("_AVG"): 14 stems, not 12
  - the 2 extras are YEARS_BEGINEXPLUATATION and FLOORSMAX (less than 50% empty)
  - the 41 columns over 50% empty still hold 12 of the triples
- Lowest correlation in each stem (min of the 3 pairs):
  - lowest overall: YEARS_BEGINEXPLUATATION 0.962, NONLIVINGAREA 0.967, LIVINGAPARTMENTS 0.969
  - highest: YEARS_BUILD 0.989
- Every stem's lowest pair is above 0.96, so _AVG, _MODE and _MEDI are near-duplicates for all 14
- My prediction was 0.8 to 0.9, actual 0.96 to 0.99, so I was too low
- Caveat: .corr() only uses rows where both columns are filled (fine here, the triples go missing together)

### Blank vs filled (recap, train_df)
- Blank rows are somewhat riskier in EXT_SOURCE_1, COMMONAREA_AVG and HOUSETYPE_MODE (gaps of about 1 to 2 points)
- So the blank carries a little signal, don't drop these blindly

### Placeholder fix (Nov 7)
- Flagged is_placeholder BEFORE replacing 365243 with NaN, on train_df and valid_df
- train: 44,246 flagged, max 0.0, blank share 0.1799
- valid: 11,128 flagged, max -3.0, blank share 0.1809
- 44,246 + 11,128 = 55,374, matches the full-table count
- Shapes after: (246008, 123) and (61503, 123), columns match
- Prediction misses: max "just above 10,000" (actual 0.0, all values are zero or negative); blanks "20%" (actual 18.0%)
- Bugs I hit: assigning a column result to the whole table turns it into a Series; .replace() does nothing unless assigned back; .shape has no brackets

### Dropped triple duplicates (Nov 7)
- Kept _MEDI (median isn't pulled around by large values), dropped _AVG and _MODE for the 14 stems = 28 columns
- Pattern "_AVG|_MODE" matched 33, not 28: the extra 5 are standalone _MODE columns (FONDKAPREMONT_MODE, HOUSETYPE_MODE, WALLSMATERIAL_MODE, EMERGENCYSTATE_MODE, TOTALAREA_MODE). Kept them. Built the 28 names from stems instead
- Shapes after: (246008, 95) and (61503, 95)
- Same drop applied to both tables
- Open: TOTALAREA_MODE and EMERGENCYSTATE_MODE not yet run through filled_vs_blank

## Findings log (Nov 9)

### placeholder_fix function (recall of Saturday's code)
- Wrote placeholder_fix(data, column, placeholder_value) myself from a blank cell
- Order: flag FIRST (1/0 with .astype(int)), THEN np.where to blank out the fake value
- Flag name is built once: flag_name = f"is_placeholder_{column}", so each column gets its own flag
- Flag column is now called is_placeholder_DAYS_EMPLOYED (was is_placeholder on Nov 7)
- Edits the table in place, so it can't be run twice safely. If unsure, rerun the load and split cell first (random_state=33)
- Bugs I hit: .str only works on text, not numbers; chaining .eq() and .replace() loses the flag; {data} in an f-string pastes the whole table
- Expected on fresh tables: flagged 44,246 / 11,128, max 0.0 / -3.0, blank share 0.1799 / 0.1809 (train / valid).

### Python picture (slot 2)
- DataFrame = whole sheet, df.columns = header row, list = loose row, dict = label/value sheet, mask = TRUE/FALSE helper column
- [ ] is a filter: df[mask] filters rows, df.columns[mask] filters names
- .str works on text only. It makes the mask, [ ] uses it
- df["A"] = one column, df[["A"]] = one-column sheet, df[["A", "B"]] = two-column sheet
- df["A", "B"] gives KeyError (needs the inner list)

### OWN_CAR_AGE: no-car flag
- Wrote no_car_flag(data): data["has_no_car"] = data["OWN_CAR_AGE"].isna().astype(int)
- train: 162,322 flagged of 246,008. valid: 40,607 flagged of 61,503
- 162,322 + 40,607 = 202,929, matches the blank count on the full table
- My prediction: 150,000. Actual: 162,322
- The flag marks a BLANK age, not "no car": 5 rows own a car with no age, so they get 1 too (negligible)
- Safe to run twice, because it doesn't change OWN_CAR_AGE
- The blank itself is untouched. What to put in it is a Part 3 decision, worked out on train_df only

## Findings log (Nov 10)
- placeholder_fix recall: flag first, then np.where. Syntax slipped (np.where), concept stuck. Re-test in a few days
- Gotcha: running it twice gives flagged = 0. Check flagged count first (44,246 / 11,128)
- Blank vs filled on 5 columns (train_df): blank rows riskier by about 1.7 to 2.3 points, counts in six figures
- Blank patterns of HOUSETYPE, WALLSMATERIAL, EMERGENCYSTATE, TOTALAREA correlate 0.93-0.98 (near-duplicates); FONDKAPREMONT about 0.65
- Decision: one blank flag per column (5 flags), simple, can prune near-duplicates later
- Renamed has_no_car to is_no_car (drop the old column if still present)
- Final shape after clean run: (246008, 102) and (61503, 102), columns match
- Lesson: a reload resets every cleaning step, so cell order is the pipeline
- Still to do: fill values from train_df only, applied to both

## Findings log (Nov 11)

### placeholder_fix recall
- Rebuilt placeholder_fix from a blank cell: flag first, then np.where. np.where came from memory this time (was my miss on Nov 10). 
- Gotcha: running it twice gives flagged = 0 because 365243 is already NaN. Check the flagged count FIRST (44,246 train / 11,128 valid). Max and blank share alone can look fine on a second run
- Flag name is built from the column: is_placeholder_DAYS_EMPLOYED. Drop any stray old is_placeholder column
- After a clean rerun: shapes (246008, 102) and (61503, 102), columns match

### Blanks that remain (train_df)
- 40 columns have at least one blank (my guess: 40, hit)
- Roughly 24 columns are between 17% and 70% blank; the rest fall away quickly (AMT_GOODS_PRICE about 0.09%)
- DAYS_EMPLOYED shows 18% because of the placeholder blanks
- EXT_SOURCE_1 about 56% blank, EXT_SOURCE_3 about 20%

### Fill-value rules (decided)
- Median, not mean: it isn't dragged by outliers and is "the typical applicant"
- Learn every fill value from train_df ONLY, then apply the same number to both train_df and valid_df
- Why: valid_df must act like unseen future applicants. If its rows feed the fill value, information leaks into preprocessing and the validation score looks better than reality
- Flag and fill do different jobs: the flag keeps "it was blank", the fill lets a logistic scorecard run. LightGBM can take NaN natively; logistic regression cannot
- Plan: signal found = blank flag + median fill. No signal = median fill only

### Is a blank-vs-filled gap real or noise?
- Margin of luck is about 2 x sqrt(p x (1 - p) / n), p = bad rate, n = rows in the group
- 200 rows at 10% bad: margin about 4 points. 120,000 rows at 9.1%: margin about 0.2 points
- Rule: gap bigger than the margin = probably real. Gap smaller = probably luck
- The five text/area columns (120k+ rows, gaps of about 2 points) are real. Tiny-blank columns like AMT_GOODS_PRICE (about 200 rows) are noise, so median fill with no flag
- Margin is rough, and for a gap between two groups it is a bit wider. Borderline cases need a closer look

### Still to do
- Loop filled_vs_blank over the ~35 other blank columns, rank by gap, keep row counts in view
- Fill values from train_df, applied to both tables

## Findings log (Nov 12-13)

### Blank-vs-filled table (35 columns, train_df)
- Built table: column, blank_rows, blank_rate, filled_rate, gap
- Margin of the gap = sqrt(margin_blank² + margin_filled²), each margin = 2*sqrt(p*(1-p)/n). Don't subtract margins, combine them. The smaller group dominates
- Rule: gap bigger than margin = probably not luck (about 95%), smaller = can't tell from luck
- Caveat: tiny groups can give a zero margin (AMT_ANNUITY, about 12 blanks), so add a minimum row count. Flipped formula: n = 4*p*(1-p)/margin²
- My prediction: 15 columns pass. Actual: 23 (miss). Smallest blank group was 33,182 rows, so the min-row rule never bit on those 23

### Clusters of blank patterns
- Bureau six (AMT_REQ_CREDIT_BUREAU_*): blank-pattern correlation 1.0, same 33,182 blanks, 10.35% vs 7.72% bad
- 13 _MEDI columns: correlation lower (my guess "lower" was right), 0.64 to 0.98. Two clusters:
  - A (size/shape): APARTMENTS, YEARS_BEGINEXPLUATATION, ELEVATORS, ENTRANCES, FLOORSMAX, LIVINGAREA, NONLIVINGAREA (BASEMENTAREA, LANDAREA looser)
  - B (age/extras): YEARS_BUILD, COMMONAREA, FLOORSMIN, LIVINGAPARTMENTS, NONLIVINGAPARTMENTS
  - Between A and B only about 0.64 to 0.75
- EXT_SOURCE_1, EXT_SOURCE_3: own blank patterns
- OWN_CAR_AGE: covered by is_no_car

### Flag decisions
- Drop duplicate FLAGS, keep all columns (values differ, median fill later)
- Plan: 1 bureau flag + 2 building flags (A, B) + 1 each for EXT_SOURCE_1 and EXT_SOURCE_3 = 5 new flags
- Expected shape after flags: (246008, 107) and (61503, 107)

### Concept in my own words
- CI answers "how far could this number be off from luck alone?" Shrinks with more rows (4x rows = half the margin)

### Still to do
- Add the 5 flags with blank_flags on both tables, check shapes and column match
- Fill values: median per column from train_df ONLY, applied to both

## Findings log (Nov 15)

### Blank flags
- 5 new flags: AMT_REQ_CREDIT_BUREAU_YEAR (stands for the bureau six), APARTMENTS_MEDI (cluster A), YEARS_BUILD_MEDI (cluster B), EXT_SOURCE_1, EXT_SOURCE_3
- BASEMENTAREA_MEDI and LANDAREA_MEDI ride with cluster A
- Shape 102 -> 107 on both tables (my prediction hit), columns matched, bureau flag sum 33,182

### Text columns
- 16 text columns (dtype str), not 4. 6 have blanks: NAME_TYPE_SUITE (<1%), OCCUPATION_TYPE (31%), FONDKAPREMONT_MODE, HOUSETYPE_MODE, WALLSMATERIAL_MODE, EMERGENCYSTATE_MODE

### OCCUPATION_TYPE
- Predicted blank riskier. Actual: blank SAFER, 6.54% vs 8.77% on 77,010 blank rows (miss)
- Blank overlaps the DAYS_EMPLOYED blank (corr 0.69), probably pensioners, but not total
- Decision: add a blank flag. About half the signal is unique, far from the 0.96+ near-duplicates I dropped
- Tradeoff: one more column, some overlap with the placeholder flag

### Median fill
- 34 numeric columns with blanks (40 minus 6 text)
- Bug: & binds tighter than >, so wrap each condition in brackets
- Medians come from train_df only, stored in a dictionary (column: median), and the same dictionary fills both tables
- DAYS_EMPLOYED median: -1,650
- Result: 0 blanks left in the 34 columns on both tables
- Why a dictionary: valid_df never feeds a number, so train-only is visible in the code

### Bugs and lessons
- Rebuilding a flag after the placeholder is blanked gives all zeros -> NaN correlation. Use DAYS_EMPLOYED.isna() instead
- A mask must be the same length as what it filters (16-name mask on 107 names = IndexError)
- Shapes drifted: train 108 vs valid 107. Cause: stray is_placeholder_DE in train_df's memory. Check with set(train.columns) - set(valid.columns)
- Always add flags to both tables the same way

### Tomorrow's order
1. Restart, run all cells top to bottom (placeholder_fix once per table)
2. One cell: blank_flags on ["OCCUPATION_TYPE"] for both tables
3. Check shapes match (expect 108) and column lists are equal
4. Text columns: blanks become "unknown"

## Findings log (Nov 16)
- Occupation flag added to both tables: 77,010 train / 19,381 valid, shape 108 on both, columns match
- Text columns filled with "Unknown" (np.where loop, same list on both tables). No train-only worry: "Unknown" isn't learned from data. The flag keeps who was blank
- Bug: restart wiped the median fill, so 34 numeric columns were still blank. Reran the dictionary and fill
- Bug: print inside the loop fired 6 times
- Final check: 0 blanks on both tables (prediction hit)
- Cleaning DONE. Next: WoE and binning

## Findings log (Nov 17)

### Saving clean data
- Saved train_clean.parquet and valid_clean.parquet in data/processed/ (gitignored). Reload in one line instead of rerunning the whole pipeline
- Round-trip check: (246008, 108) and (61503, 108), 0 blanks

### Leakage tell-back
- valid_df[fill_cols].fillna(valid_df[fill_cols].median()) is WRONG: validation feeds its own median into preprocessing (leakage). Learn the median on train, apply to both

### WoE and IV (age, train_df only)
- WoE = per-band risk score = ln(% of all goods / % of all bads). Negative = riskier than average, positive = safer, 0 = like everyone
- IV = one number per variable, adds up the bands' contributions: sum of (goods share - bads share) x WoE
- (My first recall said "WoE measures predictive power", that is IV, not WoE)
- age = -DAYS_BIRTH / 365, 5 equal-count bands via pd.qcut (about 49,200 rows each, so no thin bands)
- Bad rate falls steadily with age. Prediction "young is riskiest": hit
- WoE from -0.36 (age 20.5-32) to +0.48 (age 56-69), monotonic
- My guess of -0.5 and 1.5: miss on size. WoE is only big when the two shares are far apart (here the biggest gap is 19% vs 28%)
- IV = 0.0799, "weak" bucket (0.02 to 0.1). No IV bucket predicted beforehand
- Two tails do most of the work: youngest 0.0307, oldest 0.0375, together about 85%. Middle band about 0
- Bug: .sum() inside a column assignment copies one total into every row. Keep totals in a variable
- "sum" in the groupby = number of bads (TARGET is 0/1), so "bads = count - goods" is redundant

### Rule
- Band edges and WoE values come from train_df ONLY. valid_df reuses the same edges, never re-cut.

### Still to do
- Rebuild the WoE table from a blank cell (chunk 21)
- Apply the same edges to valid_df
- First logistic scorecard (Nov 18 checkpoint)
## Findings log (Nov 17-18)

### Saving clean data
- Saved train_clean.parquet and valid_clean.parquet in data/processed/ (gitignored)
- Round-trip check: (246008, 108) and (61503, 108), 0 blanks

### Leakage tell-back
- valid_df[fill_cols].fillna(valid_df[fill_cols].median()) is WRONG: validation feeds its own median into preprocessing (leakage). Learn on train, apply to both

### WoE and IV (age)
- WoE = per-band risk score = ln(% of all goods / % of all bads). Negative = riskier, positive = safer, 0 = like everyone. IV = one number per variable (my first recall of "predictive power" was IV, not WoE)
- age = -DAYS_BIRTH / 365, 5 equal-count bands via pd.qcut (about 49,200 rows each)
- Train: WoE -0.36 (youngest) to +0.48 (oldest), monotonic. IV = 0.0799 (weak). Prediction "young riskiest": hit. My WoE guess of -0.5 / 1.5: miss on size
- Valid (check only, same train edges): WoE -0.40 to +0.48, IV 0.092. Pattern holds, so it's not a train-only fluke
- Bugs: qcut("age") quoted the word instead of the column; last lines pointed at the old `result` table; groupby used train's age_band on valid_df -> empty table (use valid_age_band); .sum() in a column assignment copies one total down every row; .isna().nunique() always says 1 or 2

### Applying WoE to both tables
- Edges from train via qcut(retbins=True), outer edges widened to -inf / inf so valid ages outside the train range still land in a band
- .map(lookup) = VLOOKUP: train WoE table maps each band to its value on BOTH tables. Labels must match exactly, so cut train with the same widened edges too
- Check: age_woe has 0 blanks and 5 distinct values on train (hit).

### Naive baseline
- Same score for everyone = train bad rate (0.0807), learned from train only
- Predicted AUC 0.5. Actual on valid_df: 0.5 (hit). Every real model has to beat this

### Rule
- Band edges and WoE values come from train_df only.

### Still to do
- Confirm valid age_woe: 0 blanks, 5 distinct values
- Rebuild the WoE table from a blank cell again in a few days (chunk 21)
- One-feature logistic model on age_woe.
- Then more WoE features, first scorecard

## Findings log (Nov 19)

### First logistic model (age only)
- X = train_df[["age_woe"]] (double brackets: model needs a 2D table), y = train_df["TARGET"]
- Fit on train only, predict_proba(X_valid)[:, 1] = PD, roc_auc_score(y_valid, pd_valid)
- My guess: AUC 0.7. Actual: 0.585 (miss), Gini about 0.17. Age is a weak variable (IV 0.08), so one feature can't rank well
- Baseline 0.5 -> age-only 0.585. Next rung: more WoE features

### DAYS_EMPLOYED plan (Option B)
- Option A (train only on non-placeholder) rejected: can't score the 18% who are placeholders, and drops the safest group
- Option B: real values get 5 quantile bands (edges from train rows where flag = 0, outer edges -inf/inf), placeholder rows get their own "placeholder" band, WoE for all 6 bands from train, map onto both tables
- de_band(df): pd.cut with train edges -> astype(str) -> overwrite flagged rows with "placeholder". Returns a column; assign it with train_df["de_band"] = ...

### Concepts
- band is a pandas Series (one label per row), not a list, so it can take a True/False mask
- Function returning a column is safer than editing the table in place (placeholder_fix lesson)

### Still owed
- Why must edges and WoE come from train_df only? (my words)
- Confirm valid age_woe: 0 blanks, 5 distinct values
- value_counts on de_band: placeholder should be 44,246
- WoE and IV table for de_band, map onto both tables, refit with age_woe + de_band
- Naive baseline AUC 0.5 done

## Findings log (Nov 21)

### Flag wipe and rebuild
- Reloaded train_clean.parquet / valid_clean.parquet: shapes fine (246008, 108) and (61503, 108) but is_placeholder_DAYS_EMPLOYED summed to 0 on both. The Tuesday save had already been wiped by the run-it-twice trap
- Fix: rebuilt the flag from the raw DB by ID lookup (SK_ID_CURR -> DAYS_EMPLOYED == 365243, mapped onto both tables). Sums: 44,246 train / 11,128 valid = 55,374, matches the full table
- Resaved the parquets, re-checked the flag sum after reload
- Lesson: verify the flag sum BEFORE saving and AFTER loading. Any in-place cell is a trap on rerun, so reload before a new stage

### Naive baseline and logistic recap
- Naive baseline: every applicant gets train bad rate (0.0807), AUC 0.5
- predict_proba gives 2 columns (P(good), P(bad)); [:, 1] = all rows, P(bad) column = the PD. model.classes_ tells the column order
- Probability beats a 0/1 verdict: lets me rank, move the cut-off, price risk, and AUC needs the ranking
- Model learns the two classes from y_train

### DAYS_EMPLOYED banding (Option B)
- 5 quantile bands on real values only (flag = 0, edges from train, ends widened to -inf / inf) + 1 "placeholder" band
- Value counts: placeholder 44,246, five real bands about 40,350 each
- Bands: -inf to -3674 / -3674 to -2162 / -2162 to -1250 / -1250 to -617 / -617 to inf
- WoE: -0.37 (shortest jobs) rising to +0.46 (longest), monotonic. Placeholder +0.43 (bad rate 5.4%), sits near the longest-job band, consistent with the pensioner idea
- IV = 0.106 ("medium"), beats age's 0.080
- .map(t["woe"]) on both tables; labels match because valid was cut with train edges
- No predictions written for this section (first-time exploring)

### Models (AUC on valid_df)
| Model | AUC |
|---|---|
| Naive baseline | 0.500 |
| Age only | 0.585 |
| DAYS_EMPLOYED only | 0.592 |
| Age + DAYS_EMPLOYED | 0.605 (Gini about 0.21) |
- Combining helps only +0.013 over the best single feature: age and job length overlap (older = longer jobs)

### Bugs and lessons
- X must be a table (double brackets), y one flat column (single brackets) -> y = train_df["TARGET"], not [["TARGET"]] (that caused the column_or_1d warning)
- y was accidentally set to de_woe (predicting WoE from WoE): y is always TARGET
- iv total copied down every row again: keep totals in a variable

## Findings log (Nov 22)

### WoE and IV for DAYS_EMPLOYED and EXT_SOURCE (train only)
- Rebuilt DAYS_EMPLOYED banding from a blank cell: IV 0.1058, matches Saturday. Bug: [0], [1] instead of [0], [-1] on the edges (bins must increase monotonically). Bug: iv_part used counts, not shares
- Blank rows get their own band; edges come from real rows only (flag = 0). qcut on the filled column fails: duplicate edges, because the median fill piles up
- IV: EXT_SOURCE_1 0.144 (WoE -0.68 to +1.02, blank band about -0.06), EXT_SOURCE_2 0.279, EXT_SOURCE_3 0.313. All monotonic
- Prediction: EXT_SOURCE_1 lowest IV (hit), size about 0.2 (between lowest and the others). My guess of the top spot: ___

### Single-feature AUC on valid
| Model | AUC |
|---|---|
| Naive baseline | 0.500 |
| Age | 0.585 |
| DAYS_EMPLOYED | 0.592 |
| EXT_SOURCE_1 | 0.576 |
| EXT_SOURCE_2 | 0.648 |
| EXT_SOURCE_3 | 0.640 |
- Highest IV (ext3) is not the highest AUC (ext2): IV and AUC measure different things

### Bug: valid misalignment
- First ext AUCs were about 0.50 despite high IV. Valid bad rate per WoE was flat at about 8%, train fell 15% -> 3.6%: right values, wrong people
- Check that caught it: valid_df.groupby(woe_col)["TARGET"].mean() must fall as WoE rises. Run it right after every map
- Fix: cut straight from valid_df[col] with train edges, then .map
- Lesson: AUC about 0.50 on a high-IV feature means misaligned data, not a weak feature

### Concepts
- .map = VLOOKUP: band label -> WoE from the train table, applied to both tables
- predict_proba [:, 1] = P(bad); the model learns its 2 classes from y_train
- Probabilities beat 0/1: ranking, movable cut-off, pricing
- Flag naming is inconsistent (is_placeholder_DAYS_EMPLOYED vs flagged_EXT_SOURCE_n vs none vs two blank labels). Fix: pass flag as a function input, one label string
- Saved parquets had a wiped placeholder flag -> rebuilt from raw DB by ID. Verify flag sums before saving and after loading

### Function woe_table(train, valid, col, flag=None, ...)
- Read it once. Fit on train (edges, WoE), transform both. Safe to run twice. Rebuild from blank cell Monday
- Tests: IV age 0.0799, DE 0.106, ext1 0.144, ext2 0.279, ext3 0.313

### Plan Mon-Fri
- Mon: reload, verify flags, rebuild woe_table, test age and DE
- Tue: ext1-3, five-feature scorecard
- Wed: KS, calibration, lift (thin)
- Thu: LightGBM with 5-fold CV
- Fri: SHAP, cut-off sums. Sat: README, model card, business summary. Sun: buffer

## Findings log (Nov 23)

### woe_table function (chunk 22)
- woe_table(train, valid, col, flag=None, label="blank", out=None): edges from real train rows only (flag = 0), one band rule inside so train and valid can't drift, WoE table from train, .map onto both tables, returns (g, iv)
- Rebuilt from a blank cell with hints
- Test: age IV 0.0799, DAYS_EMPLOYED IV 0.1058, both match my hand-built tables
- Valid alignment check passed: bad rate falls as WoE rises
  - age_woe: 0.116, 0.093, 0.080, 0.064, 0.052
  - de_woe: 0.112, 0.107, 0.094, 0.071, 0.054, 0.050

### Bugs I hit
- Parameter with a default (flag=None) can't come before one without (col)
- qcut belongs to pandas: pd.qcut(column, 5, retbins=True), not table.qcut
- Everything inside a nested def needs indenting; return b must sit outside the if flag
- New names go on the LEFT of =: train_band, valid_band = band(train), band(valid)
- groupby must use train_band, not b (b only exists inside band)

### Status vs plan
- About 5 days behind on the scorecard (target was Nov 18). Cleaning done, woe_table done
- Cut order if I slip again: PSI and lift thin, then SHAP depth. README and model card stay

## Nov 24 notes

**WoE function on EXT_SOURCE**
- ran woe_table on ext1, ext2, ext3. IV: 0.144 / 0.279 / 0.313, same as my hand-built tables
- checked valid: bad rate falls as WoE rises for all three (ext1 flattens a bit at the blank band, fine)

**Scorecard v1**
- 5 features: AUC 0.718, Gini 0.437
- my guess was about 0.7 (hit), ext3 biggest (hit), sign "+" (miss, it's negative)
- coefficients: de -0.59, age +0.02, ext1 -0.65, ext2 -0.86, ext3 -0.86
- coefficient = weight on log-odds of bad. negative because higher WoE = safer, model predicts bad
- dropped age: AUC 0.7184 without it, so it adds nothing (guess "barely moves": hit)
- v1 = de, ext1, ext2, ext3

**Tomorrow:** KS, quick calibration, lift

## Nov 25
- KS 0.325 (guess 0.33, hit). Peak at PD 0.0877: 62% of bads seen vs 29.5% of goods
- Mean PD 0.0808 vs real 0.0807
- Lift: top decile 2.86x (guess 2.75), safest decile 1.56% (guess <3%, hit)
- Calibration: pred vs actual within about 1 point in every decile, biggest gap decile 8 (14.3 vs 13.2)
- Bad rate falls steadily 23.1% to 1.6%, no zigzag
- Tell-back: top decile pred 0.20 vs actual 0.12 means model OVER-estimates risk
- Still owed: why train-only, why band defined once, why IV 0.08 gives coef near 0

## Nov 26
- LightGBM (300 trees, lr 0.05, numeric cols only, no tuning): valid AUC 0.7504, Gini ~0.50 vs scorecard 0.718 (guess 0.74-0.76: hit)
- Train AUC 0.8125 vs valid 0.7504: mild overfit (gap ~0.06)
- 5-fold CV on train only: 0.7483, 0.7560, 0.7469, 0.7555, 0.7512; mean 0.7516, std 0.0037. Stable, valid wasn't a fluke
- Text columns left out for first pass (category conversion didn't stick, de_band must stay out). Add later and compare
- CV = how stable the score is, not how high. Valid stays untouched as final exam
- Still owed: calibration of LightGBM (mean PD vs 0.0807), why train-only, why band defined once, why IV 0.08 gives coef near 0

## Nov 27: cut-off table (scorecard v1, valid)
| cut | approval | bad rate |
| 5% | 39.7% | 3.1% |
| 8% | 62.2% | 4.2% |
| 10% | 72.2% | 4.9% |
| 15% | 86.7% | 6.1% |
| 20% | 94.2% | 7.0% |
- Tighter cut-off: fewer approved, cleaner group (my prediction: hit)
- 10% cut-off: ~72% approved, bad rate 4.9% vs 8.07% overall
- Still owed: why train-only, why band defined once, IV 0.08 vs coef near 0
- Next: SHAP, LightGBM calibration, README, model card

## Nov 28 notes

**Rebuild day (blank cells, minimal peeking)**
- rebuilt woe_table. bugs: out default needs `out = out or ...`, .astypes typo, loop var d vs df, inplace=True returns None (don't assign it)
- IVs all match: age 0.0799, DE 0.1058 (needs flag=), ext1 0.1436, ext2 0.2789, ext3 0.3130
- DE without flag gave 0.0979 (placeholders polluted the edges). ext1 without flag crashed qcut (filled pile = duplicate edges)
- valid alignment: bad rate falls as WoE rises for all five
- scorecard v1 (de, ext1-3): AUC 0.7184
- age needs the minus: -DAYS_BIRTH/365

**Metrics rebuilt**
- KS 0.3252 (same as Wed). peak PD ~0.088: 62% of bads vs 30% of goods
- decile table matches Wed: top lift 2.86, safest 1.56%
- pd_sc is a numpy array, not a Series. wrap in DataFrame for pandas methods

**LightGBM calibration**
- mean PD 0.0805 vs real 0.0807 (guess: hit). reason: starts at the 8.07% average, nudges cancel out
- top decile lift 3.29 (guess ~3.2, hit), actual 26.5%, pred 26.8%. safest decile 1.33%
- pred vs actual within ~0.5pt every decile, so still well calibrated
- LightGBM uses raw numeric columns, NOT WoE (WoE dropped from feats)

**One-liners (my words)**
- train-only: valid's TARGET would leak into bands/WoE, score looks better than reality
- band rule once: same edges, can't drift (ext2 bug)
- IV 0.08 but coef ~0: age overlaps with job length and EXT scores, adds nothing new (AUC 0.7184 without it). my first answer "mild power" was only half
- WoE does two jobs: lets each band have its own risk (non-straight), puts all variables on one log-odds scale. text columns are only a bonus

**Concepts I got loose, now clear**
- lift = group bad rate / overall. decile = 10 equal piles by PD
- model health: ranking (AUC/KS), calibration, stability (CV), overfit gap, sense-check
- my mix-up: logistic vs LightGBM and text. neither reads raw text, LightGBM needs category type

**Ladder:** naive 0.500 / scorecard 0.718 / LightGBM 0.750
**Still to do:** SHAP, README, model card, business summary, PSI (thin), clean top-to-bottom run

## Nov 29 (late) notes

**v1 notebook, how far did I get**
- sections 0 to 5 done, section 6 half done (LightGBM fit done, CV and LightGBM KS still to run)
- section 3 asserts passed: 0 blanks, columns match, shape (246008, 108), TARGET mean 0.0807
- my assert said 95 but the real sum was 96 (122 cols + flag + age = 124, minus 28). lesson: an assert is only as right as the sum behind it, and if one fails after an in-place step, don't just rerun the cell

**Section 4: scorecard (fresh notebook)**
- AUC 0.7184, Gini 0.4367, coefs -0.58 to -0.86, valid bad rate falls as WoE rises for all four. same as the old notebooks, so the clean pipeline reproduces

**Section 5: metrics**
- KS 0.3252, mean PD 0.0808 (real 0.0807)
- deciles: top lift 2.86 (23.1% bad), safest 1.6%, pred vs actual within about a point everywhere
- how I read it: ranking works (bad rate falls steadily), and the probabilities can be trusted
- cut-offs: 5% = 39.7% approved / 3.1% bad, 8% = 62.2% / 4.2%, 10% = 72.2% / 4.9%, 15% = 86.7% / 6.1%, 20% = 94.2% / 7.0%
- tighter cut-off = fewer approved, cleaner group (my prediction was right)

**Section 6: LightGBM (so far)**
- valid AUC 0.7504, train AUC 0.8125, mild overfit
- 90 features, not 91 like before. the old list had the junk is_placeholder column that doesn't exist any more, so that's expected
- numeric columns only, no WoE, text left out for now

**Still to do**
- CV (guess ~0.7516, std ~0.004) and LightGBM KS / deciles
- section 7, then README, model card, business summary
- run-all from a restart to prove it reproduces

**Plan:** Mon 1.5h and Tue 1.5h to finish. SHAP and PSI go under planned improvements.

## Nov 30 notes

**v1 notebook finished (sections 0 to 7)**
- ran the CV and LightGBM KS cells, filled section 7
- 5-fold CV on train only: 0.7483, 0.7560, 0.7469, 0.7555, 0.7512, mean 0.7516, std 0.0037. matches valid AUC 0.7504, so it's stable, not a lucky slice
- LightGBM KS 0.372 (scorecard 0.325).
- mean PD 0.0805 vs real 0.0807, top-decile lift 3.29 (actual 26.5%), safest decile 1.33%
- pred vs actual within about 0.5pt in every decile, so well calibrated

**The ladder**
| Model | AUC | Gini | KS |
|---|---|---|---|
| Naive | 0.500 | 0 | 0 |
| Scorecard (4 WoE vars) | 0.718 | 0.437 | 0.325 |
| LightGBM (numeric cols) | 0.750 | 0.50 | 0.372 |

**Decision: text columns in LightGBM**
- left out for v1 on purpose (select_dtypes number only). fair comparison, and the notebook says so
- v2 idea: convert to category, give valid the same categories as train, refit and compare AUC. 
- watch the old bug: loop variable `c` vs `col`

**Cut-off recap (scorecard)**
- 10% cut-off: 72.2% approved, 4.9% bad (vs 8.07% overall)


**Later (Dec extras):** SHAP, PSI, text columns, bureau tables, tuning.

## v2, knob 2: min_child_samples (7 Dec)
Fixed num_leaves=7 and scanned min_child_samples from 20 up to 50,000 (5-fold CV on train, same folds).

- 20 to 10,000: CV stayed flat (0.7556 to 0.7562), with the train/CV gap slowly shrinking (0.0159 to 0.0125). With 7 leaves the average leaf already holds ~28,000 loans, so small values of the rule never bite.
- 20,000: CV 0.7549, just passing the one-standard-error line (about 0.7530), but sitting right before the edge.
- 50,000: CV fell to 0.7361 and the gap collapsed to 0.003, because leaves can't split enough. Underfitting.

My guess had been a threshold around 10% of the data, and the cliff turned out a bit later, between 20,000 and 50,000.

Decision: min_child_samples = 10,000. CV stayed flat from 20 to 10,000, so I took the more regularised (simpler) model, and I'm staying away from the edge at 20,000. I think that's the sweet spot.

## v2, knob 3: number of trees (7 Dec)
With num_leaves=7, min_child_samples=10,000 and lr 0.05, I scored one 800-tree model per fold after 100, 200, 300, 500 and 800 trees. CV AUC: 0.7479, 0.7541, 0.7562, 0.7577, 0.7580. The gain flattens fast: 500 to 800 added only 0.0003. The train/CV gap grew from 0.006 to 0.025, as expected, since train keeps improving. The gap alone isn't the verdict, CV is.
My guess was 200. It came close (0.0004 under the one-standard-error line), but the rule says 300.
Decision: 300 trees. The one-standard-error rule picks 300, and beyond it the gains diminish (500 to 800 added only 0.0003 for a bigger gap).

## v2, knob 5: learning rate alone (7 Dec)
With 300 trees, 7 leaves and min_child 10,000, I scanned lr from 0.01 to 0.2. CV AUC: 0.7409, 0.7522, 0.7562, 0.7576, 0.7567; gap: 0.005, 0.008, 0.013, 0.021, 0.033. Too small and 300 steps can't get there (underfits); too big and train races ahead while CV slips. The one-standard-error rule (line about 0.7543) picks 0.05, so I kept it. Learning rate and number of trees are two dials for the same thing, the total distance travelled.

## v2, knobs 6-8: subsample, colsample_bytree, reg_lambda (8 Dec)
Base (7 leaves, min_child 10,000, 300 trees, lr 0.05): CV 0.7562, gap 0.0125. One-standard-error line about 0.7536.
- subsample 0.8/0.6/0.4: CV 0.7562/0.7549/0.7516. Less data per tree costs CV; 0.4 fails the line.
- colsample_bytree 0.7/0.5/0.3: CV 0.7565/0.7564/0.7562, gap down to 0.0090. No cost, so many columns are redundant.
- reg_lambda 1/10/50: no change; the model is already small, so there's little to penalise.
Choice: colsample_bytree 0.3 (same CV, smallest gap, faster). Revisit after adding the bureau features.
setting  train_auc  cv_auc  cv_std     gap
0    base     0.7688  0.7562  0.0032  0.0125
1  sub0.8     0.7675  0.7562  0.0029  0.0114
2  sub0.6     0.7650  0.7549  0.0030  0.0100
3  sub0.4     0.7593  0.7516  0.0027  0.0077
4  col0.7     0.7679  0.7565  0.0029  0.0115
5  col0.5     0.7671  0.7564  0.0030  0.0106
6  col0.3     0.7652  0.7562  0.0030  0.0090
7    lam1     0.7687  0.7562  0.0031  0.0125
8   lam10     0.7685  0.7562  0.0031  0.0123
9   lam50     0.7681  0.7561  0.0032  0.0120

## v2, knob 9: scale_pos_weight (9 Dec)
Weights 1, 2, 5, 11 (colsample 0.3 base): CV AUC flat (0.7562 to 0.7565), but mean predicted default rate went 0.081, 0.141, 0.265, 0.411 (true rate 0.0807). The weight makes the model overpredict defaults without changing the ranking, so probabilities become wrong for cut-offs. Kept weight 1. I guessed AUC would go up; it didn't.

## v2, bureau tables, day 1 (10 Dec)
Loaded bureau.csv (1,716,428 rows, 305,811 applicants) into home_credit.db. A NOT EXISTS query ran 10+ minutes without an index and seconds with one (indexed SK_ID_CURR).
44,020 of 307,511 train applicants (14.3%) have no bureau history: needs a has_bureau flag and a decision per feature (0 or blank).
Status: Closed 63%, Active 37%, Sold 0.4%, Bad debt 21 rows. Types: consumer credit and credit card are 96% of rows.
Draft features: counts (total, closed, active, by type: consumer, credit card, car, mortgage, microloan, other), debt of active credits, credit size of closed ones, how many are overdue and max days overdue. Idea for later: how recent the last credit is, share overdue, debt over credit size.
Catch: min_child_samples=10,000 means super-rare flags (like bad debt) can't be split on, so I may need to re-tune after adding bureau features.

## 13 Dec: bureau features v1
- bureau table: 1.7M rows, 305,811 applicants, 14.3% of train have no file
- squashed to 1 row/applicant in SQL (GROUP BY + CASE WHEN): counts by status and type, active debt, closed credit, overdue, recency. 17 cols
- left join on SK_ID_CURR (like VLOOKUP). counts -> 0 (no file = 0 credits), amounts/lateness/recency stay blank (LightGBM handles blanks), + has_bureau flag
- CV, same folds, tuned config: 0.7562 -> 0.7590 (+0.0028, up in 5/5 folds)
- lesson 1: feats had only 90 cols after kernel restart (text cols missing), baseline came out 0.7505. Always print len(feats) and check baseline reproduces before trusting a comparison
- lesson 2: new all-zero column = red flag (credit_closed bug)
- small gain: crude features, min_child 10,000 can't split rare flags (n_bad_debt = 21 rows), colsample 0.3 may be too low now

## 13 Dec: bureau v2 (4 more features)
- added n_credit_1y (credits opened last 365d), credit_active, util_active (debt_active/credit_active, NULLIF for no active credits), max_overdue_amt (30% blank)
- util_active tails (-309, 382): negative debt quirk + over-limit/tiny credit size. harmless for trees, would need capping for linear/scorecard
- CV same folds, tuned config: no bureau 0.7561 -> bureau v1 0.7590 -> v2 0.7617 (+0.0027, 5/5 folds)
- lesson: after kernel restart, feats/category conversion/join must run in order (feats 90 vs 106 bit me twice). Run top to bottom

## 14 Dec: bureau v2 + notebook tidy
- 4 more bureau features (n_credit_1y, credit_active, util_active = debt_active/credit_active, max_overdue_amt). util_active has tails (-309 to 382): negative-debt quirk and over-limit/tiny credit sizes. Harmless for trees, would need capping for linear models.
- CV, same folds, final config: no bureau 0.7562, with bureau 0.7615 (+0.0053, up in 5/5 folds). Numbers moved by ~0.0002 vs before because feats column order changed and colsample 0.3 picks random columns. Differences under 0.0002 are noise.
- full story: numeric only 0.7516, text 0.7560, tuned 0.7562, bureau v1 0.7590, bureau v2 0.7615. New information (text, bureau) gave more than tuning.
- notebook tidy: 20_credit_scoring_v2 = fast pipeline (run all in a few min), 21_experiments_v2 = all tuning scans. Lesson: cells must run in order, print len(feats) = 106 every time, and assert the join doesn't change rows.
- SQL rebuild-from-blank (3-col GROUP BY): got there with hints (needed GROUP BY and SK_ID_CURR in SELECT). Repeat in a couple of days with a new table.

## 16 to 17 Dec: SHAP, gender, calibration
- SHAP (TreeExplainer, 10k train sample). top 3 = EXT_SOURCE_2/3/1, same as single-feature AUC (0.655/0.650/0.583). age and DAYS_BIRTH dropped out of the top 15: duplicates + shared info, credit gets split.
- CODE_GENDER was 6th in SHAP. dropped as a protected attribute: CV 0.7615 -> 0.7605 (-0.0010, worse in 5/5 folds). proxies (occupation, organisation) remain.
- after the drop: top 3 unchanged, EXT_SOURCE_1 0.13 -> 0.15, n_active enters the top 15 (more active credits = riskier).
- waterfall for the riskiest of 10k: f(x) = 0.76 log-odds = 68% PD vs 8% average. led by EXT_SOURCE_2 (0.036) and _3 (0.21). SHAP shows what the model leaned on, not what caused default.
- calibration (out-of-fold, 10 equal buckets): mean predicted = mean actual = 0.0807. bucket 1 pred 1.55% vs actual 1.24%, bucket 10 pred 26.5% vs actual 27.3%. slightly cautious at the safe end, slightly optimistic at the risky end, gaps < 1pp. actual rate rises in every bucket (ranking works). usable as is, note the gaps.
- AUC = ranking, calibration = honest percentages. scale_pos_weight kept AUC but broke calibration (mean PD 0.41).

## 19 Dec: sensitivity test B (what-if shifts)
- Fixed final model, changed one input, same people.
- Riskiest applicant (PD 68.1%): EXT_SOURCE_2 0.036 -> 0.50 gives 47.4%. Sweep 0.1..0.9: 64.9% down to 32.0%, flat at 0.8-0.9 (trees are staircases), one big step at 0.6->0.7.
- util_active sweep: flat ~59% for 0-0.6, then 65% at 0.8, 68% at 1.0. Only reacts when nearly maxed out.
- 1,000 random applicants, EXT_SOURCE_2 +0.10: avg PD 7.78% -> 6.52%, 90.7% safer, 0% riskier.
- Reading: direction sensible, size believable, no reversals. Shows behaviour, not causation.
- Did not guess the first two, got the shape right on the third; keep practising sense of scale.

## 20 Dec: PyTorch prep (data for the MLP)
- Installed torch 2.16 (CPU), added to requirements.
- MLP is fussier than LightGBM: no blanks, numbers on one scale, text needs to become numbers. Everything learned (clip limits, medians, mean, std) comes from the learning rows of each fold only, never te.
- Counts: 15 text cols (16 minus CODE_GENDER, I dropped it) + 112 numeric = 127. Final matrix: 112 numeric + 7 "was blank" flags = 119 numeric inputs, plus 15 integer-coded text cols for embeddings.
- Looked at the data before clipping. Three kinds of weird:
  - errors (income 117M, 261 bureau checks in a quarter): clip at 1st/99th percentile
  - skewed money sums (income, credit, annuity, goods price, credit_active/closed, debt_active, max_overdue_amt): signed log1p (debt can go negative). Skew e.g. income 354 -> 0.16, credit_closed 211 -> -1.8
  - real but rare (max_days_overdue 2,792 days, n_overdue, n_microloan, n_mortgage): log, but NO clip, since the long tail is the signal. Still skewed (mostly zeros), expected.
- Rule I learned: skew is only about shape. Ask three things: could this number really exist, is it a placeholder or quirk, is it real but rare. Business sense + a look at the data.
- Checks passed: no NaNs, mean about 0 and std about 1, category codes inside embedding sizes.
- Watch: rare columns still have big z-scores after scaling. If training looks jumpy, look there first.
- Next: build the MLP (embeddings + numeric), one fold first, then the same 5 folds as LightGBM (0.7605). Early stopping must use a slice of the learning rows, not te. Guess first.

## 21 Dec: PyTorch challenger (embedding MLP vs LightGBM)
- Model: 15 text cols -> embeddings (size 4), + 119 numeric inputs, layers 128 -> 64 -> 1, dropout 0.2, Adam. Untuned, defaults. About 20s per fold on CPU.
- Stop epoch picked on a 10% slice of the learning rows (best weights restored), te scored once per fold. Same 5 folds as LightGBM.
- Overfits after about epoch 8 (inner-slice AUC 0.7623 peak, then down to 0.7557), same lesson as the trees.
- Result: MLP [0.7492, 0.7587, 0.752, 0.7565, 0.7579] mean 0.7549 +- 0.0037, LightGBM 0.7605 +- 0.0026. GBM wins all 5 folds, about 0.006 AUC (Gini 0.521 vs 0.510).
- Net is less stable (bigger std, best epoch 3 to 8). Inner slice said 0.7623 for fold 1 but te said 0.7492: picking the epoch on a slice flatters you.
- My guess was "higher", wrong. Why trees likely won: sharp thresholds (util_active staircase), blanks/skew handled natively, my MLP untuned vs a tuned GBM. Untested: lossy preprocessing, noisy features.
- Keep the GBM as the final model. Call it an "untuned MLP baseline", not "nets lose".

## 22 Dec: holdout opened once
- Final model: LightGBM, 127 features (no gender), settings unchanged since CV. Holdout 61,503 rows, bad rate 8.07%.
- Holdout AUC 0.7577, Gini 0.5154, KS 0.3882 (CV 0.7605 +- 0.0026; v1 scorecard Gini 0.437, KS 0.325).
- Avg predicted PD 0.0804 vs actual 0.0807. Calibration by decile within about 1pp; largest miss bucket 9 (14.4% pred vs 15.6% actual); slightly optimistic at the risky end, same as the out-of-fold check.
- Holdout 0.0028 under CV, about one fold-std, so no sign of overfitting the tuning.
- My guess was a very wide "+-5%", right but not informative. Make it sharper next time.
- Saved predictions to data/processed/holdout_pred.npy for PSI and the fairness audit (tomorrow). No model changes after this.

## 23 Dec: PSI (train vs holdout)
- PSI = sum of (holdout% - train%) x ln(holdout% / train%) over 10 train-quantile bins + a bin for blanks. Under 0.1 stable, 0.1-0.25 watch, over 0.25 act.
- Model score (predicted PD) and 10 top features: all 0.0001-0.0003. Expected, the holdout is a random split of the same pool (chance-only PSI about 0.0002 by hand).
- My guess: features about 0.001 (right order), model score higher than features (wrong: 0.0002, same as features). Model is regularised so it barely memorises; in-sample vs new scores look alike.
- Caveat: random split means this shows the method works, not that there is no real-world drift. No time dimension in the data.

## 25 Dec: fairness audit (holdout, gender kept aside for checking only)
- Gender is not a model input. Audited outputs by gender on the 61,503 holdout rows (1 XNA row skipped).
- F: n 40,532, actual 7.01%, pred 7.35%, gap +0.33pp, AUC 0.7561, flagged (top 10% riskiest) 8.0%.
- M: n 20,970, actual 10.12%, pred 9.39%, gap -0.74pp, AUC 0.7499, flagged 13.8%.
- Guesses: men higher actual (right), predicted still differs via proxies (right), calibration gap similar (partly: both small, opposite signs).
- Model recovers about 2/3 of the real gap (2.0pp vs 3.1pp) without seeing gender, so proxies carry it.
- Slightly under-predicts men, over-predicts women; plausible link to dropping gender (untested). AUC difference within noise.