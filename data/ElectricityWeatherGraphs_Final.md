# Electricity, weather and market conditions: final figures

These are the figures used in the group report for the research question:
**How do energy market conditions influence electricity prices and battery trading opportunities in Great Britain?**

The analysis uses half-hourly data from January 2022 to December 2025. Prices are the GB day-ahead hourly electricity price (the Low Carbon Contracts Company's Intermittent Market Reference Price, IMRP) in £/MWh.

Image files are in the `figures/` folder next to this file.

**Contents**

1. [When is electricity most expensive?](#figure-1-when-is-electricity-most-expensive)
2. [Price by weather, at cheap, mid and expensive gas](#figure-2-price-by-weather-at-cheap-mid-and-expensive-gas)
3. [What matters most for the electricity price?](#figure-3-what-matters-most-for-the-electricity-price)
4. [When in the day do windier and sunnier days differ?](#figure-4-when-in-the-day-do-windier-and-sunnier-days-differ)
5. [Storage output and price over the day](#figure-5-storage-output-and-price-over-the-day)
6. [Data sources and attribution](#data-sources-and-attribution)

---

## Figure 1: When is electricity most expensive?

![Average price by hour of day and month, 2023-2025](figures/1_price_heatmap.png)

*Average GB day-ahead electricity price by hour of day and month, 2023–2025 (£/MWh); 2022 is excluded so the gas crisis does not dominate the colour scale. Data: LCCC.*

How to read it: darker cells mean a higher average price. Each cell is the average for one month and one hour of the day (UK time).

File: `figures/1_price_heatmap.png`

---

## Figure 2: Price by weather, at cheap, mid and expensive gas

![Median price by wind speed and by temperature at three gas-price levels](figures/3_price_by_weather_and_gas.png)

*Median GB electricity price by wind speed at 100 m (left) and by temperature (right) on cheap, mid-priced and expensive gas days, 2022–2025. Data: LCCC; ONS; Open-Meteo.*

How to read it: each line is the median price within ten equal-sized slices of the weather variable. Days are split into the cheapest, middle and most expensive third of daily gas prices.

File: `figures/3_price_by_weather_and_gas.png`

---

## Figure 3: What matters most for the electricity price?

![Estimated change in price for a one standard-deviation increase in each condition](figures/4_price_drivers.png)

*Estimated change in GB day-ahead electricity price (£/MWh) for a one standard-deviation increase in each condition, 2022–2025, with 95% confidence intervals. Two models are shown: weather and gas only, and the same plus demand, wind output and net imports. Data: LCCC; NESO; ONS; Open-Meteo.*

How to read it: a dot to the right of the grey zero line means higher prices when that condition rises, and a dot to the left means lower prices. The horizontal bars are 95% confidence intervals. Both models control for hour of day, month and weekends.

File: `figures/4_price_drivers.png`

---

## Figure 4: When in the day do windier and sunnier days differ?

![Price by hour of day relative to the monthly average, on windier and calmer days and on sunnier and duller days](figures/wind_sunny_hourly_differences.png)

*Price by hour of day relative to the monthly average (£/MWh) on windier and calmer days (left) and sunnier and duller days (right), 2022–2025, with 95% confidence intervals. Data: LCCC; NESO; Open-Meteo.*

How to read it: a day counts as windier or sunnier if it is above the median for its own month. The lines show the average difference from that month's average price at each hour, and the shaded bands are 95% confidence intervals.

File: `figures/wind_sunny_hourly_differences.png`

---

## Figure 5: Storage output and price over the day

![Average storage output and average day-ahead price by hour of day](figures/5_storage_vs_price.png)

*Average GB storage output (MW, bars) and average day-ahead price (£/MWh, line) by hour of day, 2022–2025. Data: NESO generation mix; LCCC.*

How to read it: bars show average storage output (left axis) and the line shows the average price (right axis). Storage output is as reported in the NESO generation mix.

File: `figures/5_storage_vs_price.png`

---

## Data sources and attribution

| Source | Used for | Licence |
|---|---|---|
| Historic Demand Data, National Energy System Operator (NESO) | Demand, embedded wind and solar, interconnector flows, pumped storage | NESO Open Data Licence |
| Historic generation mix and carbon intensity, NESO | Generation by fuel (MW), carbon intensity | NESO Open Data Licence |
| IMRP actuals, Low Carbon Contracts Company (LCCC) | GB day-ahead hourly electricity price (£/MWh) | Open Government Licence v3.0 |
| System Average Price (SAP) of gas, Office for National Statistics (source: National Gas Transmission) | Daily gas price (p/kWh, converted to £/MWh) | Open Government Licence v3.0 |
| Historical Weather API, Open-Meteo | Temperature, wind speed (100 m), humidity, rain, direct radiation | CC BY 4.0 |

Supported by National Energy SO Open Data.

Weather data by [Open-Meteo.com](https://open-meteo.com/), licensed CC BY 4.0.

The NESO Open Data Licence is not on the module's approved list. An exception was granted by the module tutor on 11 December 2026.
