# Results status: point-in-time rerun on 2026-07-28

The full workflow has been run locally after downloading all 300 stocks.

- Prices: Tencent Securities through `stock_zh_a_hist_tx` (back-adjusted).
- Valuation: Baidu Gushitong through `stock_zh_valuation_baidu` (PB and total
  market value). Sparse observations are carried forward only within each
  stock, so every month-end uses that stock's latest available observation.
- Financial indicators: Tonghuashun through `stock_financial_abstract_ths`.
  The source does not provide announcement dates; the pipeline uses the latest
  statutory disclosure deadline for each quarterly/annual report, which is a
  conservative proxy and should be disclosed in any report.

The local raw-data snapshot used for this run contains 300 files in each active
raw-data category. Raw files are excluded from version control; the repository
contains the processed data under `data/processed/`, the source code under
`src/`, and the active tables and figures under `results/`. At each month-end,
the eligibility screen uses only the preceding one year of prices: 271 to 299
stocks met the 60% coverage threshold across the 60 rebalances. The resulting
factor panel has 17,257 rows and produced 254 complete Friday-ending weekly
observations from 2021-07-09 to 2026-06-26.

Main conclusion under the revised methodology: only the small-stock long-short
portfolio is significant across the five primary HAC tests after Holm correction
(weekly mean 0.535%, Newey-West p=0.00147, Holm p=0.00737). The other four
factor-difference series do not pass that threshold. Quarterly-winner
persistence is not supported by the count-preserving permutation test (0.316
observed versus 0.353 null mean; p=0.7596).

Important limitation: `constituents.csv` is a July 2026 CSI 300 cross-section,
not historical membership by date. Therefore all historical claims remain
subject to survivorship bias and must not be generalized to the contemporaneous
CSI 300 without a historical constituent data source. The selected data sources
also do not provide dynamic historical ST flags, so no static current-name ST
screen is used or presented as a historical ST filter.
