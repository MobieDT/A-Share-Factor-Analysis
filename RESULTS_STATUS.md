# Results status: reproduced run on 2026-07-24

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
`src/`, and the active tables and figures under `results/`. Factor construction
retained 296 stocks after the availability screen, formed 60 month-end
cross-sections, and produced 254 complete Friday-ending weekly observations
from 2021-07-09 to 2026-06-26.

Main conclusion under the revised methodology: only the small-stock long-short
portfolio is significant across the five primary HAC tests after Holm correction
(weekly mean 0.535%, Newey-West p=0.00144, Holm p=0.00720). The other four
factor premiums do not pass that threshold. Quarterly-winner persistence is
not supported by the count-preserving permutation test (0.316 observed versus
0.353 null mean; p=0.7596).

Important limitation: `constituents.csv` is a July 2026 CSI 300 cross-section,
not historical membership by date. Therefore all historical claims remain
subject to survivorship bias and must not be generalized to the contemporaneous
CSI 300 without a historical constituent data source.
