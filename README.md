# German Energy Transition Analytics

> End-to-end analytics project on Germany's day-ahead electricity market (2024–2025) — from raw SMARD CSVs through DuckDB analytics to an interactive Tableau Public dashboard. Surfaces the structural shifts reshaping the market for industrial buyers in the renewable-transition era.

![Python](https://img.shields.io/badge/python-3.11-blue.svg)
![DuckDB](https://img.shields.io/badge/DuckDB-analytics-FFF000.svg)
![Tableau](https://img.shields.io/badge/Tableau-Public-E97627.svg)
![Pandas](https://img.shields.io/badge/pandas-2.x-150458.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

**[ 🔴 Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/marwan.mohamed4076/viz/GermanyDay-AheadElectricityMarket2024-2025/Dashboard1)**

---

## Business question

> _"How has Germany's electricity market reshaped between 2024 and 2025, and what does it mean for an industrial electricity buyer planning a 5-year procurement strategy?"_

## Key findings

- **Negative-price hours rose +25% year-over-year** (457 → 573 hours), and the deepest negative price worsened from -€135 to -€250/MWh. Negative prices are a structural feature of the market now, not a curiosity.
- **The midday "duck dip" is deepening.** Hour-13 negative hours grew from 72 → 99 (+37%) while evening peaks rose from €121 to €136/MWh. Solar dominates midday; fossils set night prices.
- **Sunday averages €59/MWh vs Wednesday's €96 — a 38% gap.** Weekends produce 59% of all negative-price hours despite being only 29% of the calendar. Load-shifting to weekends is a real procurement lever.
- **Volatility is rising in both daily range and within-month stddev**, trending upward through 2025. Forecasting and hedging are getting structurally harder.

These translate directly into procurement implications: shift flexible load to weekends and midday windows, hedge asymmetrically against winter spikes, build storage for renewable curtailment opportunities, and reset volatility assumptions in long-dated contracts.

## Dashboard preview

The dashboard combines four analytical views:

| View                              | Story                                                                      |
| --------------------------------- | -------------------------------------------------------------------------- |
| **Monthly trend (dual-axis)**     | Winter-2025 price spike + spring-2025 negative-hour explosion in one chart |
| **Intraday curve (2024 vs 2025)** | The "duck curve" deepening — midday cheap, evening expensive               |
| **Day-of-week pattern**           | Sunday is 38% cheaper than Wednesday; weekends absorb negative prices      |
| **Volatility evolution**          | Both intraday range and within-month stddev trending up                    |

## Stack

| Layer                    | Tool                                            | Why                                                                    |
| ------------------------ | ----------------------------------------------- | ---------------------------------------------------------------------- |
| **Ingestion**            | Python · pandas                                 | Standard for messy CSVs (semicolon delimiter, European number formats) |
| **Storage**              | Apache Parquet                                  | 5–10× smaller than CSV, preserves types, industry-standard             |
| **Analytical warehouse** | DuckDB                                          | Embedded analytical engine, SQL over Parquet, no infrastructure        |
| **Visualisation**        | Plotly (notebooks) · Tableau Public (dashboard) | Interactive HTML for exploration, hosted dashboard for delivery        |
| **Notebooks**            | Jupyter                                         | Narrated, recruiter-readable analysis                                  |

## Data source

[**SMARD**](https://www.smard.de/en) — Bundesnetzagentur's official German electricity market data platform. CC BY 4.0 licence. Day-ahead spot prices, hourly resolution, 2024-01-01 to 2025-12-31, German/Luxembourg bidding zone plus 16 neighbouring zones.

## Repository layout

```
de-energy-analytics/
├── README.md                         this file
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_data_ingest.ipynb          download + clean SMARD → Parquet
│   └── 02_eda.ipynb                  DuckDB analytics, find the patterns
├── data/
│   ├── README.md                     source documentation
│   ├── raw/                          original SMARD CSVs (gitignored)
│   └── processed/
│       └── day_ahead_prices_2024_2025.parquet
└── dashboard/
    ├── data/                         Tableau-ready CSV exports
    │   ├── hourly_prices.csv
    │   ├── intraday_by_year.csv
    │   ├── monthly_trend.csv
    │   ├── day_of_week.csv
    │   └── monthly_volatility.csv
    ├── germany_energy.twb            Tableau workbook
    └── screenshots/                  README screenshots
```

## Run it yourself

```bash
# 1. Clone
git clone https://github.com/MarwanMohamed01/de-energy-analytics.git
cd de-energy-analytics

# 2. Install
pip install -r requirements.txt

# 3. Open the notebooks in Jupyter
jupyter notebook

# 4. (Optional) View the Tableau workbook
# Open dashboard/germany_energy.twb in Tableau Public Desktop
```

To extend with more historical data: download additional SMARD CSV exports (2-year batches) and re-run `01_data_ingest.ipynb` — the cleaning template handles any year range.

## License

MIT — see [`LICENSE`](./LICENSE).

## Author

**Marwan Mohamed** — AI Engineer based in Berlin.

[GitHub](https://github.com/MarwanMohamed01) · [LinkedIn](https://www.linkedin.com/in/marwan-mohamed-3a7650214/) · marwan.mohamed.abdallah@gmail.com
