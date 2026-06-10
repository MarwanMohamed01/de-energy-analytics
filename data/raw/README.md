# Data sources

All electricity market data downloaded from **SMARD** (Strommarktdaten), the Bundesnetzagentur's official German electricity market platform.

- Platform: https://www.smard.de/en
- Download center: https://www.smard.de/en/downloadcenter/download-market-data
- Licence: Creative Commons Attribution 4.0 International (CC BY 4.0)

## Datasets used

| Dataset | SMARD category | Resolution | Period | File pattern |
|---|---|---|---|---|
| Day-ahead spot prices | Market → Day-ahead prices | Hourly | 2020-01-01 → 2026-06-01 | `Day-ahead_prices_*.csv` |
| Realised generation by source | Generation → Actual generation | Hourly | 2020-01-01 → 2026-06-01 | `Realised_generation_*.csv` |
| Realised consumption | Consumption → Actual consumption | Hourly | 2020-01-01 → 2026-06-01 | `Realised_consumption_*.csv` |
| Cross-border physical flows | Market → Cross-border physical flows | Hourly | 2020-01-01 → 2026-06-01 | `Cross-border_*.csv` |

## Folder layout

- `raw/` — original SMARD CSV downloads (gitignored, regenerate by re-downloading from SMARD)
- `processed/` — cleaned Parquet files (committed, small enough to ship in repo)

## CSV format notes (SMARD specifics)

- Delimiter: **semicolon** (`;`), not comma
- Decimal separator: **comma** (`,`)
- Date format: `DD.MM.YYYY HH:MM`
- Missing values: empty cells or `-` characters
- Encoding: UTF-8

Load with pandas:

```python
df = pd.read_csv(
    "data/raw/Day-ahead_prices.csv",
    sep=";",
    decimal=",",
    parse_dates=False,  # we'll parse the date column manually
)
```

## Citation

> Bundesnetzagentur — SMARD Electricity Market Data. https://www.smard.de
