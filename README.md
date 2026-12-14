# ST445_Project
## GB electricity prices and battery trading opportunities

Group: 30
Candidate IDs: 88652, 88956, 84442, 90467, 91972 

This repository contains the data pipeline behind the consultancy report: data collection, storage in SQLite, preparation, exploration and modelling, and visualisation. The study period is 1 January 2022 to 31 December 2025.

## Requirements
* Python 3.13 (Tested in Google Colab, 3.13.18)
* Install the dependencies: `pip install -r requirements.txt`
* No API keys, passwords or credentials are required to run the pipeline.

## How to reproduce the pipeline
Run the notebooks in the order below. Each writes to the SQLite database at `data/processed/energy.db`, which later notebooks read from. The database is not committed, so running the notebooks rebuilds it from the raw files. The notebooks must all be run from `data/notebooks`.

1. `data/notebooks/extract_energy.ipynb` — reads the NESO demand CSV file and writes the `demand` table
2. `data/notebooks/clean_elec_price.ipynb` — cleans the LCCC day-ahead prices and writes the `prices` table
3. `data/notebooks/Weather_Analysis_2022_2025_backup.ipynb` — reads the committed raw Open-Meteo file, or downloads it if missing and writes the `weather` table
4. `data/notebooks/ProjectCode_Visuals.ipynb` — cleans the daily gas prices and reads the NESO generation file, writes the `generation` and `gas_prices` tables, and produces the exploratory figures. This notebook must run before `combine.ipynb`
5. `data/notebooks/combine.ipynb` — joins every source into the `analysis` table
6. `data/notebooks/feature_columns.ipynb` — reads `analysis` and `prices`, writes `features_hourly`, fits regression and random forest 
7. `data/notebooks/battery.ipynb` — battery simulation 
8. `data/notebooks/market_analysis v2.ipynb` — daily price spread, regression, correlation analysis and extreme-day comparison
9. `data/notebooks/battery_rf_backtest.ipynb` — uses the 2025 random forest price predictions to simulate battery trading and compares strategies against perfect foresight
10. `data/notebooks/combined_graphs.ipynb` — reads `analysis` and produces the combined exploratory charts of price against weather, gas, wind/solar and storage, saved to `data/figures`. It only needs the `analysis` table, so it can run any time after step 5

Steps 1 to 4 each build one or two tables independently and may be run in any order, but all four must complete before step 5.

## Data sources and licences
Raw files are committed unmodified. All cleaning happens in the notebooks.

| Source | Used for | Licence | Raw file |
|---|---|---|---|
| [NESO Historic Demand Data](https://neso.energy/data-portal/historic-demand-data) | Demand (ND, TSD), embedded wind and solar, interconnector flows, pumped storage | NESO Open Data Licence | `data/Energy_demand/demanddata_2022.csv` to `demanddata_2025.csv` |
| [NESO Historic generation mix and carbon intensity](https://www.neso.energy/data-portal/historic-generation-mix) | Generation by fuel (MW), carbon intensity | NESO Open Data Licence | `data/Generation_data/NESO_generationmix_carbonintensity.csv` |
| [LCCC IMRP actuals](https://dp.lowcarboncontracts.uk/dataset/imrp-actuals) | GB day-ahead hourly electricity price (£/MWh) | OGL v3.0 | `data/Energy_price/imrp_actuals.csv` |
| [ONS System Average Price (SAP) of gas](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/systemaveragepricesapofgas) | Daily gas price (p/kWh, converted to £/MWh) | OGL v3.0, source National Gas Transmission | `data/price_data/Daily_Weekly_Gas_Price_UK_261126.xlsx` |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Temperature, wind speed (100 m), humidity, rain, direct radiation | CC BY 4.0 | `data/weather_data/weather_raw_hourly_2022_2025.csv` |

All sources were retrieved in November and December 2026. The weather data is downloaded by code from the Open-Meteo API; the other four sources were downloaded from the pages linked above and committed unmodified.

**Attribution.** The NESO datasets are used under the [NESO Open Data Licence](https://www.neso.energy/data-portal/NESO-open-licence), whose terms are based on version 3.0 of the Open Government Licence with specific amendments for NESO. As that licence requires: *Supported by National Energy SO Open Data*. Electricity price data is published by the Low Carbon Contracts Company under OGL v3.0. Weather data © Open-Meteo, licensed CC BY 4.0.

## Database
`data/processed/energy.db` (rebuilt by the notebooks, not committed).

| Table | Rows | Content |
|---|---|---|
| `demand` | 70,128 | NESO demand data, half-hourly UTC |
| `generation` | 70,128 | NESO generation mix by fuel (MW), half-hourly UTC |
| `prices` | 35,064 | LCCC day-ahead price, hourly UTC |
| `gas_prices` | 70,128 | Daily gas SAP expanded to half-hourly |
| `weather` | 70,128 | Open-Meteo weather on a half-hourly grid; radiation and rain re-aligned to the half hours they cover.
| `analysis` | 70,128 | All sources joined on `datetime` |
| `features_hourly` | 35,064 | Hourly modelling features built from `analysis` and `prices` |
| `battery_daily` | 1,461 | Daily battery revenue (£) for a 1 MW / 2 MWh battery under three strategies: perfect foresight, fixed schedule and seasonal schedule (seasonal is empty for 2022) |
| `daily_market` | 1,461 | Daily market indicators: price spread, residual demand, wind, solar, gas price and weather, joined with daily battery revenue |

Half-hourly and hourly tables store timestamps as ISO-8601 text in UTC. The daily tables (`battery_daily`, `daily_market`) use the UK settlement date (`YYYY-MM-DD`).

## Known issues and data quality notes
- The weather data is drawn from a single location (52.4862, −1.8904, near Birmingham), so it is a national proxy rather than a weighted picture of where wind and solar capacity is sited.
- The NESO generation mix has seasonal decomposition applied to correct missing or irregular points, so some values are estimated rather than measured.
- A small number of records show coal generation after the last coal-fired power station closed on 30 September 2024 (4 records, mean 111 MW).
- Electricity prices are hourly and gas prices are daily, so both are held constant across the half-hours of the period they cover. The half-hourly table therefore contains repeated values for these two sources.
- The gas day runs 05:00–05:00, but each half-hour is assigned the gas price of its UK settlement day. This is a documented simplification.
- The untuned random forest's battery backtest revenue can differ slightly between machines (about £30,060–£30,090 in our tests, under 0.1%). Its deep trees are sensitive to small floating-point differences, which can change the chosen trading hours on a few days. All other results, including the tuned random forest, reproduce exactly.

## Declaration
Every member committed their own work under their own GitHub account. The commit history has not been squashed or rewritten.
