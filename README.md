# Federal Reserve Policy & Money Market Rates Monitor

> **Independent portfolio project built on public data (FRED), Jan 2024 – Dec 2026.**

*Related project: [U.S. Equity Market Briefing Dashboard](https://github.com/cassem96-arch/Sapiens-market-briefing-dashboard).*

![Executive Dashboard](charts/00_dashboard.png)

## What this project does

Monitors Federal Reserve policy transmission across overnight money markets — Effective Fed Funds (DFF), SOFR, OBFR, Interest on Reserve Balances (IORB), 3-Month T-Bills, and Bank Prime — flagging funding-rate spikes.

1. **Extract**: Public FRED CSV snapshots archived in `data/raw/` with SHA-256 checksums in `data/raw/SOURCES.json`.
2. **Clean (pandas)**: Aligns all series on one `daily` calendar, truncates to the common end date (`2026-12-14`), logs every dropped/forward-filled value, and guarantees zero NaNs.
3. **Transform**: Computes period-over-period changes, `20`- and `50`-period moving averages, rolling volatility, drawdowns from running peak, unusual-move alerts (no look-ahead), and tercile regimes.
4. **Analyze (SQL / DuckDB)**: Five business questions executed with DuckDB SQL over a star schema (`sql/` -> `output/sql_results/`).
5. **Model for Power BI**: Ready-to-load star-schema CSVs (`output/powerbi/dim_date.csv`, `dim_series.csv`, `fact_observations.csv`).
6. **Communicate**: One-page KPI dashboard, five supporting charts, `RESULTS.md`, and a plain-language `briefing_memo.md`.
7. **Test**: 10 `pytest` checks covering checksums, cleaning, metric math, star-schema integrity, and DuckDB SQL reconciliation.

## Key results (2024-01-01 to 2026-12-14)

See **[RESULTS.md](RESULTS.md)** for every computed table and **[briefing_memo.md](briefing_memo.md)** for the one-page analyst memo.

- **771 trading days** analyzed (`2024-01-01` to `2026-12-14`), with **0** missing values remaining after cleaning.
- **Secured Overnight Financing (SOFR) (`SOFR`)**: latest **4.14%** (-1.24 pp vs end-2023), currently in **Uptrend**.
- **Period range for Secured Overnight Financing (SOFR)**: low of **3.50%** (2026-05-20) to high of **5.40%** (2024-01-02).
- **Unusual-move alerts**: **66** flagged for `SOFR` (|change| > 2x prior 20-period std dev).
- **Secured Overnight Financing (SOFR) (`SOFR`)**: latest **4.14%** (-1.24 pp since end-2023).
- **Overnight Bank Funding (OBFR) (`OBFR`)**: latest **4.13%** (-1.19 pp since end-2023).

## Charts

### Primary Trends
![Primary Trends](charts/01_primary_trends.png)

### Moving Averages & Unusual-Move Alerts
![Moving Averages and Flags](charts/02_moving_averages_flags.png)

### Drawdowns from Peak
![Drawdowns](charts/03_drawdowns.png)

### Regime Behavior & Calendar-Year Breakdown
![Regime Comparison](charts/04_regime_comparison.png)
![Yearly Breakdown](charts/05_yearly_breakdown.png)

## Data sources

All series come from the Federal Reserve Bank of St. Louis (FRED) CSV endpoint (`https://fred.stlouisfed.org/graph/fredgraph.csv?id=<SERIES_ID>`). Raw files are archived verbatim in `data/raw/` with SHA-256 hashes in `data/raw/SOURCES.json`.

| Series ID | Description | Frequency | FRED Page | Pulled (CT) | Coverage |
|---|---|---|---|---|---|
| `DFF` | Effective Federal Funds Rate | Daily, percent | [DFF](https://fred.stlouisfed.org/series/DFF) | 2026-12-18 04:46 CT | 1954-07-01 to 2026-12-16 |
| `SOFR` | Secured Overnight Financing (SOFR) | Daily, percent | [SOFR](https://fred.stlouisfed.org/series/SOFR) | 2026-12-18 04:46 CT | 2018-04-03 to 2026-12-16 |
| `OBFR` | Overnight Bank Funding (OBFR) | Daily, percent | [OBFR](https://fred.stlouisfed.org/series/OBFR) | 2026-12-18 04:46 CT | 2016-03-01 to 2026-12-16 |
| `IORB` | Interest on Reserve Balances | Daily, percent | [IORB](https://fred.stlouisfed.org/series/IORB) | 2026-12-18 04:46 CT | 2021-07-29 to 2026-12-18 |
| `DTB3` | 3-Month Treasury Bill Rate | Daily, percent | [DTB3](https://fred.stlouisfed.org/series/DTB3) | 2026-12-18 04:46 CT | 1954-01-04 to 2026-12-16 |
| `DPRIME` | Bank Prime Loan Rate | Daily, percent | [DPRIME](https://fred.stlouisfed.org/series/DPRIME) | 2026-12-18 04:46 CT | 1955-08-04 to 2026-12-14 |

## SQL business questions (`sql/`)

| Query | Business Question |
|---|---|
| `q1_yearly_summary.sql` | How did each series perform by calendar year (2024, 2025, 2026 YTD)? |
| `q2_unusual_moves_by_year.sql` | How many unusual moves occurred per series per year (up vs. down)? |
| `q3_extremes_and_drawdowns.sql` | What were each series's period min, max, and deepest drawdown from peak? |
| `q4_regime_performance.sql` | How do series behave across Low, Medium, and High `SOFR Rate` regimes? |
| `q5_latest_snapshot_and_top_moves.sql` | What is the latest trend read and which dates saw the largest single-period moves? |

## Power BI star schema (`output/powerbi/`)

Load `dim_date.csv`, `dim_series.csv`, and `fact_observations.csv` into Power BI and relate:
- `fact_observations[date_key]` -> `dim_date[date_key]` (many-to-one)
- `fact_observations[series_id]` -> `dim_series[series_id]` (many-to-one)

## Reproduce locally

```bash
pip install -r requirements.txt
python src/pipeline.py
pytest -v
```
