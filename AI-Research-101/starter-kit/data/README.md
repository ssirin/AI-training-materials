# Dataset: German power prices, load and renewables, 2019–2024

File: `de_power_prices_2019_2024.csv` (52,608 hourly rows, one per hour from 1 January 2019 00:00 to 31 December 2024 23:00 German local time).

| Column | Meaning | Unit |
|---|---|---|
| `timestamp_utc` | Start of the hour, in UTC (ISO 8601, `Z` suffix) | — |
| `price_eur_mwh` | Day-ahead price, bidding zone **DE-LU** (Germany–Luxembourg) | EUR/MWh |
| `load_mw` | Electricity load, **Germany** | MW (hourly mean) |
| `solar_mw` | Solar generation, Germany | MW (hourly mean) |
| `wind_onshore_mw` | Onshore wind generation, Germany | MW (hourly mean) |
| `wind_offshore_mw` | Offshore wind generation, Germany | MW (hourly mean) |

## Things to notice before any analysis

- **Time zone.** Timestamps are UTC. German calendar years and hours of the day are in local time (CET in winter, CEST in summer). Convert before you group by year or hour.
- **Units.** Generation and load are average power over the hour in MW, so each value is also the energy in MWh for that hour. Prices are in EUR per MWh.
- **Two geographies.** Prices are for the DE-LU bidding zone. Load and generation are for Germany only.
- **Frequency.** The API delivers generation and load in 15-minute steps. `tools/fetch_data.py` averaged them to hours. Prices were hourly in this period.
- **Missing values.** None in this extract. Check again if you download a different period.

## Source and licence

- Source: Energy-Charts API, Fraunhofer ISE (`https://api.energy-charts.info`, endpoints `/price` and `/public_power`), downloaded 17 November 2026 by `tools/fetch_data.py`.
- Prices: the API states "CC BY 4.0 (creativecommons.org/licenses/by/4.0) from Bundesnetzagentur | SMARD.de".
- Load and generation: the API documentation (`https://api.energy-charts.info`, checked 8 December 2026) states "Unless stated otherwise, the data provided by the Energy-Charts API is licensed under the CC BY 4.0 license. Proper attribution to Energy-Charts.info as the source is required."
- Cite as: Energy-Charts (Fraunhofer ISE), data from Bundesnetzagentur | SMARD.de.
