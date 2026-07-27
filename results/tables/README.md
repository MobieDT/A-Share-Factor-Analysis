# Table status

`3_anova.csv` is a legacy table created before the methodology revision. It is
retained only to preserve the historical report; it is not valid evidence for
the final report because Q1-Q5 returns in the same week are not independent.

Running `python src/analysis.py` now produces
`3_quintile_repeated_measures.csv`, which reports a Friedman repeated-measures
test with week as the blocking variable.

All files in this directory remain conditional on the pre-revision processed
returns until the raw data are restored and `python src/build_factors.py` is
run. See `../../RESULTS_STATUS.md`.
