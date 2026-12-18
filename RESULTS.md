# RESULTS: Federal Reserve Policy & Money Market Rates Monitor

*Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.*

All numbers below were computed by `python src/pipeline.py` from the raw FRED snapshot in `data/raw/`. Analysis window: **2024-01-01 to 2026-12-14** (771 trading days).

## Data cleaning log

- Frequency: **daily** (warm-up from `2023-09-01`)
- Rows loaded (incl. warm-up): **1205**
- Holiday / all-missing rows dropped: **0**
- Partial rows after common end date dropped: **4**
- Single-series gap values forward-filled: **124**
- Missing values remaining after cleaning: **0**
- Observations in 2024-2026 analysis window: **771**

## Period summary (2024-01-01 to 2026-12-14)

| Series | Start (Pre-2024) | Latest | 2024-2026 Change | Min (Date) | Max (Date) | Unusual Moves | Latest Trend |
|---|---|---|---|---|---|---|---|
| Effective Federal Funds Rate (`DFF`) | 5.33% | 4.14% | -1.19 pp | 3.62% (2026-05-19) | 5.33% (2024-01-01) | 16 | Uptrend |
| Secured Overnight Financing (SOFR) (`SOFR`) | 5.38% | 4.14% | -1.24 pp | 3.50% (2026-05-20) | 5.40% (2024-01-02) | 66 | Uptrend |
| Overnight Bank Funding (OBFR) (`OBFR`) | 5.32% | 4.13% | -1.19 pp | 3.61% (2026-05-21) | 5.33% (2024-03-28) | 44 | Uptrend |
| Interest on Reserve Balances (`IORB`) | 5.40% | 4.15% | -1.25 pp | 3.65% (2025-12-11) | 5.40% (2024-01-01) | 8 | Uptrend |
| 3-Month Treasury Bill Rate (`DTB3`) | 5.20% | 4.28% | -0.92 pp | 3.52% (2026-01-07) | 5.26% (2024-02-23) | 68 | Uptrend |
| Bank Prime Loan Rate (`DPRIME`) | 8.50% | 7.25% | -1.25 pp | 6.75% (2025-12-11) | 8.50% (2024-01-01) | 8 | Uptrend |

## Calendar-year breakdown (2024, 2025, 2026 YTD)

| Series | Year | Observations | Start | End | Year Change | Unusual Moves | Up Flags | Down Flags |
|---|---|---|---|---|---|---|---|---|
| Effective Federal Funds Rate | 2024 | 262 | 5.33% | 4.33% | -1.00 pp | 3 | 0 | 3 |
| Effective Federal Funds Rate | 2025 | 261 | 4.33% | 3.64% | -0.69 pp | 5 | 2 | 3 |
| Effective Federal Funds Rate | 2026 | 248 | 3.64% | 4.14% | +0.50 pp | 8 | 5 | 3 |
| Secured Overnight Financing (SOFR) | 2024 | 262 | 5.38% | 4.49% | -0.89 pp | 26 | 14 | 12 |
| Secured Overnight Financing (SOFR) | 2025 | 261 | 4.49% | 3.87% | -0.62 pp | 21 | 13 | 8 |
| Secured Overnight Financing (SOFR) | 2026 | 248 | 3.87% | 4.14% | +0.27 pp | 19 | 12 | 7 |
| Overnight Bank Funding (OBFR) | 2024 | 262 | 5.32% | 4.33% | -0.99 pp | 16 | 6 | 10 |
| Overnight Bank Funding (OBFR) | 2025 | 261 | 4.33% | 3.65% | -0.68 pp | 5 | 2 | 3 |
| Overnight Bank Funding (OBFR) | 2026 | 248 | 3.65% | 4.13% | +0.48 pp | 23 | 12 | 11 |
| Interest on Reserve Balances | 2024 | 262 | 5.40% | 4.40% | -1.00 pp | 3 | 0 | 3 |
| Interest on Reserve Balances | 2025 | 261 | 4.40% | 3.65% | -0.75 pp | 3 | 0 | 3 |
| Interest on Reserve Balances | 2026 | 248 | 3.65% | 4.15% | +0.50 pp | 2 | 2 | 0 |
| 3-Month Treasury Bill Rate | 2024 | 262 | 5.20% | 4.23% | -0.97 pp | 22 | 8 | 14 |
| 3-Month Treasury Bill Rate | 2025 | 261 | 4.23% | 3.57% | -0.66 pp | 24 | 9 | 15 |
| 3-Month Treasury Bill Rate | 2026 | 248 | 3.57% | 4.28% | +0.71 pp | 22 | 18 | 4 |
| Bank Prime Loan Rate | 2024 | 262 | 8.50% | 7.50% | -1.00 pp | 3 | 0 | 3 |
| Bank Prime Loan Rate | 2025 | 261 | 7.50% | 6.75% | -0.75 pp | 3 | 0 | 3 |
| Bank Prime Loan Rate | 2026 | 248 | 6.75% | 7.25% | +0.50 pp | 2 | 2 | 0 |

## Regime analysis (SOFR Rate terciles)

Tercile cut points computed from `SOFR` over the analysis window: Low <= **3.94**, Medium, High > **4.47**.

| Series | Regime | Observations | Avg Level | Avg Change | Avg |Change| | Unusual Moves | Share Flagged |
|---|---|---|---|---|---|---|---|
| Effective Federal Funds Rate | Low | 261 | 3.69% | -0.00 pp | +0.00 pp | 7 | 2.7% |
| Effective Federal Funds Rate | Medium | 253 | 4.25% | -0.00 pp | +0.00 pp | 7 | 2.8% |
| Effective Federal Funds Rate | High | 257 | 5.16% | -0.00 pp | +0.00 pp | 2 | 0.8% |
| Secured Overnight Financing (SOFR) | Low | 261 | 3.70% | -0.00 pp | +0.02 pp | 19 | 7.3% |
| Secured Overnight Financing (SOFR) | Medium | 253 | 4.28% | -0.00 pp | +0.03 pp | 21 | 8.3% |
| Secured Overnight Financing (SOFR) | High | 257 | 5.16% | -0.00 pp | +0.01 pp | 26 | 10.1% |
| Overnight Bank Funding (OBFR) | Low | 261 | 3.69% | -0.00 pp | +0.00 pp | 21 | 8.1% |
| Overnight Bank Funding (OBFR) | Medium | 253 | 4.25% | -0.00 pp | +0.00 pp | 8 | 3.2% |
| Overnight Bank Funding (OBFR) | High | 257 | 5.15% | -0.00 pp | +0.00 pp | 15 | 5.8% |
| Interest on Reserve Balances | Low | 261 | 3.71% | +0.00 pp | +0.00 pp | 2 | 0.8% |
| Interest on Reserve Balances | Medium | 253 | 4.31% | -0.00 pp | +0.00 pp | 4 | 1.6% |
| Interest on Reserve Balances | High | 257 | 5.23% | -0.00 pp | +0.00 pp | 2 | 0.8% |
| 3-Month Treasury Bill Rate | Low | 261 | 3.73% | +0.00 pp | +0.01 pp | 23 | 8.8% |
| 3-Month Treasury Bill Rate | Medium | 253 | 4.12% | -0.00 pp | +0.01 pp | 25 | 9.9% |
| 3-Month Treasury Bill Rate | High | 257 | 4.98% | -0.00 pp | +0.01 pp | 20 | 7.8% |
| Bank Prime Loan Rate | Low | 261 | 6.81% | +0.00 pp | +0.00 pp | 2 | 0.8% |
| Bank Prime Loan Rate | Medium | 253 | 7.41% | -0.00 pp | +0.00 pp | 4 | 1.6% |
| Bank Prime Loan Rate | High | 257 | 8.33% | -0.00 pp | +0.00 pp | 2 | 0.8% |
