# st445_project
<<<<<<< HEAD
## GB electricity prices and battery trading opportunities

Group: 30 
Candidate IDs: 90467, 84442, 88956 

This repository contains the data pipeline behind the consultancy report: data collection, storage in SQLite, preparation, exploration and modelling, and visualisation. The period is 1 January 2022 to 31 December 2025.

## Requirements
- Python [TODO: the version you tested in Colab, not your laptop's]
- Install the dependencies: `pip install -r requirements.txt`
- No API keys, passwords or credentials are needed. [TODO: confirm — `extract_energy.ipynb` calls `load_dotenv()`, so check what it expects and remove it if unused.]

## How to reproduce the pipeline
Run the notebooks in this order. Each one writes to the SQLite database at `data/processed/energy.db`, which later notebooks read from. The database is not committed, so running the notebooks rebuilds it from the raw files.

[TODO: confirm the full order with the group]
   1. `data/notebooks/extract_energy.ipynb` — [TODO: what it reads and writes]
   2. `data/notebooks/clean_elec_price.ipynb` — cleans the LCCC day-ahead prices
   3. `data/notebooks/Weather_Analysis_2022_2025_backup.ipynb` — downloads and cleans the weather data
   4. `data/notebooks/ProjectCode_Visuals.ipynb` — **also builds the `gas_prices` table**, so it must run before `combine.ipynb`
   5. `data/notebooks/combine.ipynb` — joins every source into the `analysis` table
   6. `data/notebooks/feature_columns.ipynb` — [TODO]
   7. `data/notebooks/market_analysis.ipynb` — regression and random forest
   8. `data/notebooks/battery.ipynb` — battery simulation

Note: `data/price_data/CleanedDailyWeeklyFuel.ipynb` is currently empty; the gas cleaning code lives in `ProjectCode_Visuals.ipynb`. [TODO: either move the code into the gas notebook, or keep this note.]

Figures are saved to [TODO: folder]. Each figure caption in the report names the notebook section that produces it.

## Data sources and licences
Raw files are committed unmodified. All cleaning happens in the notebooks.

| Source | Used for | Licence | Raw file | Retrieved |
|---|---|---|---|---|
| [NESO Historic Demand Data](https://neso.energy/data-portal/historic-demand-data) | Demand (ND, TSD), embedded wind and solar, interconnector flows, pumped storage | NESO Open Data Licence | `data/Energy_demand/demanddata_2022–2025.csv` | [TODO: date] |
| [NESO Historic generation mix and carbon intensity](https://www.neso.energy/data-portal/historic-generation-mix) | Generation by fuel (MW), carbon intensity | NESO Open Data Licence | `data/Generation_data/NESO_generationmix_carbonintensity.csv` | [TODO: date] |
| [LCCC IMRP actuals](https://dp.lowcarboncontracts.uk/dataset/imrp-actuals) | GB day-ahead hourly electricity price (£/MWh) | OGL v3.0 | `data/Energy_price/imrp_actuals.csv` | [TODO: date] |
| [ONS System Average Price (SAP) of gas](https://www.ons.gov.uk/economy/economicoutputandproductivity/output/datasets/systemaveragepricesapofgas) | Daily gas price (p/kWh, converted to £/MWh) | OGL v3.0, source National Gas Transmission | `data/price_data/Daily_Weekly_Gas_Price_UK_261126.xlsx` | [TODO: date — file not yet committed] |
| [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) | Temperature, wind speed (100 m), humidity, rain, direct radiation | CC BY 4.0 | `data/weather_data/weather_raw_hourly_2022_2025.csv` | [TODO: date] |

**Attribution.** The NESO datasets are used under the [NESO Open Data Licence](https://www.neso.energy/data-portal/NESO-open-licence), whose terms are based on version 3.0 of the Open Government Licence with specific amendments for NESO. As that licence requires: *Supported by National Energy SO Open Data*. Weather data © Open-Meteo, licensed CC BY 4.0.

## Database
`data/processed/energy.db` (rebuilt by the notebooks, not committed).

| Table | Rows | Content |
|---|---|---|
| `demand` | 70,128 | NESO demand data, half-hourly UTC |
| `generation` | 70,128 | NESO generation mix by fuel (MW), half-hourly UTC |
| `prices` | 35,064 | LCCC day-ahead price, hourly UTC |
| `gas_prices` | 70,128 | Daily gas SAP expanded to half-hourly |
| `weather` | 70,128 | Open-Meteo weather, hourly values interpolated to half-hourly |
| `analysis` | 70,128 | All sources joined on `datetime` |

Timestamps are stored as ISO-8601 text in UTC.

## Known issues and data quality notes
- [TODO] The weather data is drawn from a single location (52.4862, −1.8904, near Birmingham), so it is a national proxy rather than a weighted picture of where wind and solar capacity sits.
- [TODO] The NESO generation mix has seasonal decomposition applied to correct missing or irregular points, so some values are estimated rather than measured.
- [TODO] A small number of records show coal generation after the last coal plant closed on 30 September 2024 (4 rows, mean 111 MW).
- [TODO] Add any other anomalies found during preparation.

## Declaration
Every member committed their own work under their own GitHub account. The commit history has not been squashed or rewritten.
=======

## Declaration

* This project was supported by National Energy SO Open Data, Low Carbon Contracts Company Data.
>>>>>>> origin/main
