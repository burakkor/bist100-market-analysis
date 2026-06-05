# BIST 100 Historical Performance & Market Dynamics Analysis (2020–2025)

A structured quantitative analysis of BIST 100 index behavior over the 2020–2025 period, covering return distribution, trend analysis, seasonality, multi-asset comparison, and foreign investor dynamics.

---

## Files

- `bist_analiz_en.ipynb` — English version
- `bist_analiz_tr.ipynb` — Turkish version

---

## Overview

This notebook investigates how BIST 100 has performed across five years of significant macroeconomic turbulence — COVID, aggressive rate cycles, currency crises, and geopolitical shocks. The analysis is built around four data sources and produces 13 charts across five analytical sections.

---

## Data Sources

| Source | Ticker / File | Description |
|---|---|---|
| BIST 100 Index | `XU100.IS` (yfinance) | Daily OHLCV, 2020–2025 |
| USD/TRY Exchange Rate | `TRY=X` (yfinance) | For USD-adjusted return computation |
| Gold Futures | `GC=F` (yfinance) | Benchmark comparison asset |
| Foreign Investor Data | `foreign_data.xlsx` (Borsa İstanbul) | Daily foreign ownership ratio & net flow |

> **Note:** `foreign_data.xlsx` must be downloaded manually from Borsa İstanbul and placed in the same directory as the notebook. The file path is configured via the `CONFIG` dict in Section 1.2.

---

## Setup

```bash
pip install numpy pandas matplotlib seaborn yfinance scipy openpyxl
```

Place `foreign_data.xlsx` in the notebook directory, then run all cells top to bottom.

To change the data file path:

```python
CONFIG = {
    "foreign_data_path": "path/to/your/foreign_data.xlsx"
}
```

---

## Structure

### Section 1 — Data Collection
- Library imports
- Data retrieval via `yfinance` for BIST 100, USD/TRY, and Gold
- Foreign investor data loaded from local Excel file
- Initial inspection with `info()`, `describe()`, `head()`

### Section 2 — Cleaning & Feature Engineering
- Timezone normalization across all datasets
- Column filtering and renaming to a standard schema
- Missing value audit (none found)
- Engineered features: `Daily_return`, `Intraday_return`, `YTD_return`, `USD`-adjusted price, `Foreign_ratio`, moving averages (MA20 / MA50 / MA100 / MA200)

### Section 3 — Single Instrument Analysis (BIST 100)
- **3.1 Return Distribution:** Histogram + KDE vs normal distribution, Q-Q plot, skewness/kurtosis/normality test
- **3.2 Price & Trend:** Closing price with moving averages, year-by-year YTD return panels
- **3.3 Seasonality:** Annual return & volatility bar charts, monthly average daily return, year × month heatmap
- **3.4 Extreme Move Days:** ±2σ classification, best/worst 10 days table, time-series scatter of outlier days

### Section 4 — Multi-Asset Analysis
- **4.1 Data Merge:** Inner join on BIST + Gold, left join with foreign investor data
- **4.2 Comparative Performance:** Normalized (base = 100) TRY vs USD BIST comparison; BIST USD vs Gold
- **4.3 Correlation Analysis:** Foreign ownership daily change vs BIST USD return — Pearson r, dual-axis chart, 90-day rolling correlation

### Section 5 — Findings & Summary
- Aggregate performance table (total return TRY/USD, annualized return/vol, Sharpe, extreme days)
- Year-by-year performance table
- Analytical conclusions on return structure, currency drag, seasonality, and foreign investor dynamics
- Explicit limitations (no causality testing, GC=F roll costs, structural breaks)

---

## Key Findings

- **TRY returns are misleading.** The nominal index appreciation over 2020–2025 is largely a currency effect; USD-adjusted BIST significantly underperforms gold over the same period.
- **Return distribution is non-normal.** Negative skew (~−0.56) and excess kurtosis (~4.57) confirm fat tails. Downside extreme days (46) outnumber upside extreme days (32).
- **No stable seasonality.** Monthly return patterns are inconsistent across years, suggesting macro regime dominates calendar effects.
- **Foreign investor correlation is regime-dependent.** Instantaneous Pearson correlation between daily foreign flow changes and BIST USD returns is low, but 90-day rolling correlation shows meaningful variation — positive in periods of elevated foreign ownership.

---

## Output Charts

| # | Chart | Section |
|---|---|---|
| 1 | Return histogram + KDE vs normal | 3.1 |
| 2 | Q-Q plot | 3.1 |
| 3 | Closing price + MA (20/50/100/200) | 3.2 |
| 4 | YTD return by year (small multiples) | 3.2 |
| 5 | Annual return bar chart | 3.3 |
| 6 | Annual volatility bar chart | 3.3 |
| 7 | Monthly average daily return bar chart | 3.3 |
| 8 | Year × month return heatmap | 3.3 |
| 9 | Extreme move days time series (±2σ) | 3.4 |
| 10 | BIST TRY vs BIST USD normalized | 4.2 |
| 11 | BIST USD vs Gold normalized | 4.2 |
| 12 | Foreign ratio + BIST USD (dual axis) | 4.3 |
| 13 | 90-day rolling correlation time series | 4.3 |

---

## Limitations

- Correlation ≠ causation. No Granger causality or VAR testing performed.
- `GC=F` is a front-month futures contract; roll costs and contango effects are not adjusted for.
- USD/TRY conversion uses daily closing rates; intraday divergence is not captured.
- The 2020–2025 window contains multiple structural breaks. Findings are period-specific.
- Foreign investor data is daily-frequency; intraday flow dynamics are not visible.
