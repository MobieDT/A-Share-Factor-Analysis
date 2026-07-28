# Result tables

These tables are produced from the point-in-time processed data under
`data/processed/`.

- `2_premium_ttest.csv` reports the primary HAC mean tests and Holm-adjusted p-values.
- `3_quintile_repeated_measures.csv` reports the Friedman repeated-measures test; the group-mean Spearman coefficient is descriptive only.
- `4_capm_regression.csv` reports the single-index CAPM regression with Newey-West HAC standard errors.
- `6_yearly_returns.csv` labels the first and final calendar-year segments as partial periods.

No independent-samples ANOVA table is used as evidence, because same-week Q1-Q5 portfolio returns are paired rather than independent.
