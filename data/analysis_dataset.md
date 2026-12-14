## The combined `analysis` dataset

### 1. Summary of the process

The project's data pipeline turns five raw sources into one half-hourly table, `analysis`, stored in the SQLite database `data/processed/energy.db`. Every later stage of the project (exploratory analysis, modelling, the battery simulation) reads from this table, not from the raw files.

#### Sources

| Source | Provider | Content | Raw resolution | Licence |
|---|---|---|---|---|
| Historic Demand Data 2022–2025 | NESO Data Portal | National demand, embedded wind and solar, pumped storage, interconnector flows | Half-hourly (settlement periods) | NESO Open Data Licence |
| IMRP actuals | Low Carbon Contracts Company (LCCC) | GB day-ahead electricity price (weighted average of EPEX Spot and Nord Pool day-ahead auctions) | Hourly | UK Open Government Licence v3.0 |
| Historic generation mix and carbon intensity | NESO Data Portal | Generation by fuel type and carbon intensity | Half-hourly | NESO Open Data Licence |
| Daily System Average Price (SAP) of gas | [check: source name] | GB daily wholesale gas price | Daily | [check] |
| Historical weather archive | Open-Meteo (point: Birmingham, 52.49°N, 1.89°W) | Temperature, wind speed at 100 m, humidity, rain, direct solar radiation | Hourly | [check: Open-Meteo licence] |

Raw files are committed to the repository so the pipeline can be re-run on exactly the data analysed: the NESO day-ahead and LCCC files are updated over time, and the NESO day-ahead file is a five-year rolling window.

#### Pipeline stages

1. **Cleaning (one notebook per source).** Each source is loaded, validated and converted to the shared time standard (below), then written to its own table: `demand`, `prices`, `generation`, `gas_prices` and `weather`.
2. **Combining (`combine.ipynb`).** All five tables are loaded from the database and joined onto the `demand` table's half-hourly grid with left joins on `datetime`. Hourly prices are joined on the start of each hour, so both half-hours in an hour receive that hour's price. Derived variables are then added, and the result is written to the `analysis` table.

#### Time standard used in every table

| Column | Meaning |
|---|---|
| `datetime` | Start of the half-hour, **UTC**. The join key for all tables. Stored as text `YYYY-MM-DDTHH:MM:SS+0000`. |
| `London_datetime` | The same moment in UK local time (GMT/BST). Use this for time-of-day, weekday and seasonal features. |
| `settlement_day` | The UK trading day the half-hour belongs to. Use this for any daily grouping (e.g. daily price spreads). |

Settlement dates were localised to Europe/London **before** converting to UTC and adding the period offset, so clock changes are handled correctly. Clock-change days contain **46** (March) or **50** (October) half-hours. These were kept as recorded, not forced to 48.

#### Validation applied to every table and to `analysis`

* 70,128 half-hours from 2022-01-01 00:00 to 2025-12-31 23:30 UTC (35,064 hours for the hourly price table)
* 0 duplicate timestamps, 0 missing values
* every consecutive gap is exactly 30 minutes (1 hour for prices)
* exactly eight non-48-period days, on the expected clock-change dates
* spot check: settlement day 1 July 2025, period 1 = 2025-06-30 23:00 UTC (BST offset applied)
* round trip: the table read back from SQLite is identical to the table written

#### Key decisions

* **Residual demand:** the demand file and the generation file both estimate embedded wind and solar. Comparing them over all 70,128 half-hours showed near-identical estimates (wind: correlation 0.994, mean gap 78 MW; solar: correlation 0.99999, mean gap 8 MW). The demand file's embedded figures are therefore used throughout, and `GEN_WIND` is transmission-connected wind only. This gives `RESIDUAL_DEMAND = ND − GEN_WIND` (see the column table).
* **Hourly prices on a half-hourly grid:** the day-ahead price is an hourly product, so both half-hours in an hour genuinely share one price. Values were repeated, not interpolated.
* **Gas prices:** each half-hour receives the gas price of its UK settlement day. A gas day actually runs 05:00–05:00, so this is a documented simplification. Prices were converted from pence/kWh to £/MWh (× 10).
* **Weather timing:** Open-Meteo reports radiation and rain as averages and totals over the **preceding** hour. They were re-aligned to the half-hours they cover (a 30-minute shift for radiation, one hour for rain). Verified: the summer radiation curve is centred at about 13:00 BST, matching solar noon.
* **Negative and extreme prices** (min −£51.52/MWh, max £1,860.85/MWh) are real market outcomes and were kept.

---

### 2. Column reference for `analysis` (45 columns)

Load the table with the project's `load_table("analysis")` function. It parses `datetime` as UTC and rebuilds `London_datetime` and `settlement_day`.

**Role** suggests how each column is meant to be used in modelling:
*Target*: what the model explains. *Driver*: a market condition expected to influence price. *Context*: useful for description or plots, not as a model input. *Key*: an identifier or time column.

#### Time and identifiers

| Column | Unit | Description | Role |
|---|---|---|---|
| `datetime` | UTC timestamp | Start of the half-hour. Join key. | Key |
| `London_datetime` | UK local timestamp | Same moment in GMT/BST. Source for hour, weekday and month features. | Key |
| `settlement_day` | date | UK trading day. Use for daily aggregation. | Key |
| `SETTLEMENT_PERIOD` | 1–50 | Half-hour number within the trading day (46 or 50 on clock-change days). Use `London_datetime` for time-of-day features instead, since period numbers shift on clock-change days. | Key |

#### Electricity price (LCCC)

| Column | Unit | Description | Role |
|---|---|---|---|
| `price_gbp_mwh` | £/MWh | GB day-ahead hourly price (IMRP). Both half-hours of an hour share one value. Can be negative. | **Target** |

#### Demand (NESO Historic Demand)

| Column | Unit | Description | Role |
|---|---|---|---|
| `ND` | MW | National Demand: demand met by transmission-connected generation. Excludes station load, pumped storage pumping and exports. Excludes demand met by embedded wind and solar. | Driver |
| `TOTAL_DEMAND` | MW | Estimated total GB consumption = `ND` + embedded wind + embedded solar. Not reduced by rooftop solar, so it shows real consumption trends. | Driver / context |
| `RESIDUAL_DEMAND` | MW | `ND − GEN_WIND`: demand left after all wind and solar, which gas, nuclear, biomass, imports and storage must meet. Expected to be the strongest demand-side price driver. | **Key driver** |
| `EMBEDDED_WIND_GENERATION` | MW | NESO estimate of wind output on local distribution networks (not metered). | Driver |
| `EMBEDDED_SOLAR_GENERATION` | MW | NESO estimate of distribution-connected solar output: effectively all GB solar. Drives midday price dips. | Driver |
| `EMBEDDED_SOLAR_CAPACITY` | MW | Estimated installed embedded solar capacity. Slow-moving trend. | Context |
| `PUMP_STORAGE_PUMPING` | MW | Demand from pumped hydro stations while pumping (positive = pumping). Shows when storage operators chose to charge: a real-world benchmark for battery behaviour. | Context |
| `NET_INTERCONNECTOR` | MW | Sum of all interconnector flows. Positive = GB net importing. | Driver |
| `IFA_FLOW`, `IFA2_FLOW`, `ELECLINK_FLOW` | MW | Flows on the GB–France links | Context |
| `BRITNED_FLOW` | MW | GB–Netherlands flow | Context |
| `NEMO_FLOW` | MW | GB–Belgium flow | Context |
| `NSL_FLOW` | MW | GB–Norway (North Sea Link) flow | Context |
| `VIKING_FLOW` | MW | GB–Denmark flow. Zero before the link started operating (late 2023). | Context |
| `MOYLE_FLOW` | MW | GB–Northern Ireland flow | Context |
| `EAST_WEST_FLOW`, `GREENLINK_FLOW` | MW | GB–Ireland flows. Greenlink is zero before September 2024. | Context |

All interconnector flows: positive = import into GB, negative = export. Zeros before a link existed are genuine (no flow), not missing data.

#### Generation mix (NESO Historic Generation Mix)

| Column | Unit | Description | Role |
|---|---|---|---|
| `GEN_WIND` | MW | Transmission-connected wind (large onshore and offshore farms). Excludes embedded wind. | Driver |
| `GEN_NUCLEAR` | MW | Nuclear output. Inflexible baseload. | Driver |
| `GEN_GAS` | MW | Gas-fired generation. | Context* |
| `GEN_COAL` | MW | Coal-fired generation. GB's last coal plant, Ratcliffe-on-Soar, closed on 30 September 2024. After that, the column is 0 except for 4 isolated half-hours (mean 111 MW, max 198 MW), each a single half-hour at about 10:00 UTC on a Wednesday (20 Nov 2024, 29 Jan 2025, 28 May 2025, 3 Dec 2025). These look like a reporting artefact and were left unchanged. | Context |
| `GEN_BIOMASS` | MW | Biomass generation. | Context |
| `GEN_HYDRO` | MW | Hydro generation. | Context |
| `GEN_IMPORTS` | MW | Imports only (no exports). Overlaps with `NET_INTERCONNECTOR`, so use one, not both. | Context |
| `GEN_STORAGE` | MW | Output from storage (pumped hydro and batteries). | Context* |
| `GEN_OTHER` | MW | Other sources. | Context |
| `GEN_GENERATION` | MW | Total generation across all sources. | Context |
| `GEN_LOW_CARBON` | MW | Total low-carbon generation (nuclear and renewables). | Context |
| `GEN_ZERO_CARBON` | MW | Total zero-carbon generation. | Context |
| `GEN_RENEWABLE` | MW | Total renewable generation. | Context |
| `GEN_FOSSIL` | MW | Total fossil generation. | Context* |
| `GEN_CARBON_INTENSITY` | gCO₂/kWh | Carbon intensity of generation. | Context |

\* Gas, fossil and storage output partly **respond to** prices (plants run, or batteries discharge, *because* the price is high). Using them as inputs to explain price introduces reverse causality, so use them descriptively, not as model drivers.

#### Gas prices

| Column | Unit | Description | Role |
|---|---|---|---|
| `gas_sap_daily_gbp_mwh` | £/MWh | Daily System Average Price of gas for the UK settlement day (converted from p/kWh × 10). Constant within each day. | **Key driver** |
| `gas_sap_7d_gbp_mwh` | £/MWh | Source's seven-day rolling average of SAP. Smoother version of the above, so use one, not both. | Driver |

#### Weather (Open-Meteo, single point: Birmingham)

| Column | Unit | Description | Role |
|---|---|---|---|
| `temperature_2m` | °C | Air temperature at 2 m. Drives heating demand. | Driver |
| `wind_speed_100m` | m/s | Wind speed at 100 m (turbine height), at one inland point only. A weak proxy for GB wind output, so prefer `GEN_WIND`. | Context |
| `relative_humidity_2m` | % | Relative humidity. | Context |
| `rain` | mm per half-hour | Rainfall, re-aligned to the half-hour it fell in. | Context |
| `direct_radiation` | W/m² | Direct solar radiation, re-aligned to the half-hour it covers. | Context |

---

### 3. Notes for modelling

* **Suggested starting drivers for price:** `RESIDUAL_DEMAND`, `gas_sap_daily_gbp_mwh`, `NET_INTERCONNECTOR`, `EMBEDDED_SOLAR_GENERATION`, `GEN_WIND`, `GEN_NUCLEAR`, `temperature_2m`, plus hour, weekday and month taken from `London_datetime`.
* **Overlapping columns (multicollinearity):** `ND`, `TOTAL_DEMAND` and `RESIDUAL_DEMAND` are strongly related. So are `GEN_IMPORTS` and `NET_INTERCONNECTOR`, the two gas price columns, and the `GEN_` totals. Pick one from each group for regression-type models.
* **Explaining vs forecasting:** all columns are same-period outturn values, which is appropriate for *explaining* prices. For a true forecast, use only information available in advance (e.g. lagged values or forecasts), since embedded wind and solar and generation are not known before the day-ahead auction.
* **Price resolution:** prices are hourly, so battery arbitrage analysis works at hourly price resolution. Within-hour half-hours have identical prices.
* **Daily statistics:** group by `settlement_day`. Clock-change days have 46 or 50 half-hours, so use means, maxima and minima rather than totals.
* **Market regimes:** 2022 was the gas crisis (gas and electricity prices far above other years). Consider a regime or year indicator, or analysing 2022 separately, and split train and test sets by time (e.g. train 2022–2024, test 2025), not randomly.
* **Weather location:** weather comes from one point (Birmingham). It is a reasonable proxy for temperature-driven demand but not for national wind or solar output, which are better captured by the generation and embedded columns.
