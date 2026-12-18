# Market Briefing Memo: Federal Reserve Policy & Money Market Rates Monitor

**As of 2026-12-14**  |  Prepared by Elliot Cassem

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

## Bottom line

As of **2026-12-14**, **Secured Overnight Financing (SOFR) (`SOFR`)** stood at **4.14%**, a move of **-1.24 pp** since the end of 2023. Its moving-average trend currently reads **Uptrend**, with **66** unusual-move alerts flagged across the 771-trading day window.

## Current dashboard snapshot

- **Effective Federal Funds Rate (`DFF`)**: latest **4.14%** (-1.19 pp since end-2023), range 3.62% to 5.33%, currently in **Uptrend** (MA20: 3.92%, MA50: 3.90%).
- **Secured Overnight Financing (SOFR) (`SOFR`)**: latest **4.14%** (-1.24 pp since end-2023), range 3.50% to 5.40%, currently in **Uptrend** (MA20: 3.97%, MA50: 3.93%).
- **Overnight Bank Funding (OBFR) (`OBFR`)**: latest **4.13%** (-1.19 pp since end-2023), range 3.61% to 5.33%, currently in **Uptrend** (MA20: 3.92%, MA50: 3.90%).
- **Interest on Reserve Balances (`IORB`)**: latest **4.15%** (-1.25 pp since end-2023), range 3.65% to 5.40%, currently in **Uptrend** (MA20: 3.94%, MA50: 3.92%).
- **3-Month Treasury Bill Rate (`DTB3`)**: latest **4.28%** (-0.92 pp since end-2023), range 3.52% to 5.26%, currently in **Uptrend** (MA20: 4.21%, MA50: 4.12%).
- **Bank Prime Loan Rate (`DPRIME`)**: latest **7.25%** (-1.25 pp since end-2023), range 6.75% to 8.50%, currently in **Uptrend** (MA20: 7.04%, MA50: 7.01%).

## Extremes and risk alerts

- **Secured Overnight Financing (SOFR) period low**: 3.50% on **2026-05-20**.
- **Secured Overnight Financing (SOFR) period high**: 5.40% on **2024-01-02**.
- **Regime thresholds (SOFR Rate)**: Low <= **3.94**, High > **4.47**.

## What to watch

- Whether SOFR spikes above IORB at quarter-ends or Treasury settlement dates, signaling repo funding tightness.
- How quickly 3-month T-Bill yields price in upcoming Federal Reserve rate adjustments ahead of DFF.

*Data: Federal Reserve Bank of St. Louis (FRED) series DFF, SOFR, OBFR, IORB, DTB3, DPRIME. Every figure is computed directly by `src/pipeline.py`; see `RESULTS.md`. Portfolio demonstration only; not investment advice.*
