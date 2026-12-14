## Battery arbitrage simulation

### 1. Purpose

This part of the project measures the **day-ahead arbitrage opportunity** for a battery in Great Britain over 2022–2025: how much a battery could earn by charging when electricity is cheap and discharging when it is expensive, and how that opportunity changed over time.

It answers the second half of the research question, *how energy market conditions influence electricity prices and battery trading opportunities in Great Britain*, by turning hourly prices into revenue. It also provides a **backtesting framework**: any trading strategy, including one driven by the group's price model, can be evaluated against the same benchmark.

Notebook: `data/notebooks/battery.ipynb`

---

### 2. Data

* **Source:** the `prices` table in `data/processed/energy.db` (LCCC IMRP GB day-ahead hourly price, £/MWh), loaded with the project's `load_table` function.
* **Why the hourly table, not `analysis`:** the day-ahead price is hourly. In the half-hourly `analysis` table each price appears twice, which would make it easy to double-count revenue. The `prices` table has exactly one row per hour.
* **Coverage:** 35,064 hours, 2022-01-01 00:00 to 2025-12-31 23:00 UTC, grouped into 1,461 UK trading days (`settlement_day`). Clock-change days have 23 or 25 hours, and the methods below handle them automatically.

---

### 3. Battery assumptions

| Parameter | Value | Meaning |
|---|---|---|
| `POWER_MW` | 1 MW | Maximum charge / discharge rate (1 MWh per hour) |
| `CAPACITY_MWH` | 2 MWh | Energy the battery can store |
| `HOURS_PER_CYCLE` | 2 | Capacity ÷ power: hours needed to fully charge, and to fully discharge |
| `EFFICIENCY` | 88% | Round-trip efficiency: buying 2 MWh returns 1.76 MWh |
| `CYCLES_PER_DAY` | 1 | At most one full charge and discharge per trading day |

A 2-hour battery is typical of recent GB installations. All results are per MW, so they scale to larger batteries of the same duration.

**Revenue for one day:**

* charging cost = sum of the prices in the charging hours × power
* discharge income = sum of the prices in the discharging hours × power × efficiency
* revenue = income − cost

Efficiency is applied on discharge, because only 88% of the energy bought can be sold back.

---

### 4. Strategy 1: perfect foresight (the upper limit)

#### Method

For each trading day, the battery is assumed to know all 24 hourly prices in advance and to pick the most profitable valid trade.

* **Charge before discharge:** for every possible split point in the day (with at least 2 hours on each side), the battery may only charge in the hours before the split and discharge in the hours after it. For each split it takes the 2 cheapest hours before and the 2 most expensive hours after, and calculates revenue. The best split is kept.
* **No loss-making trades:** the starting point is "don't trade" (revenue £0). A split is only used if it earns more than that.

**Why the split method was needed:** a first version simply took the 2 cheapest and 2 most expensive hours of each day. On **369 of 1,461 days (25%)** this required charging *after* discharging (e.g. a cheap midday after an expensive morning peak, or a cheap windy late evening after the evening peak), which a battery cannot do. Those days' revenue was overstated. The split method removes this error. For example, on 4 January 2022 the battery now charges at 03:00–04:00 and discharges into the 08:00–09:00 morning peak.

**Validation:** the method was checked by hand on 1 July 2025 (charge 12:00 and 13:00 at £67.92 and £67.32; discharge 19:00 and 20:00 at £177.68 and £167.31; revenue **£168.35**) and on a small constructed example, where it correctly rejected a wrong-order trade.

#### Results

The battery found a profitable trade on **every one** of the 1,461 days.

| Year | Annual revenue (£/MW) | Average day (£) | Typical day, median (£) |
|---|---|---|---|
| 2022 | 78,294 | 214.50 | 172.32 |
| 2023 | 35,334 | 96.81 | 75.63 |
| 2024 | 30,657 | 83.76 | 63.56 |
| 2025 | 35,109 | 96.19 | 72.30 |
| **Total** | **179,394** | 122.79 | |

* **2022 was exceptional:** more than double any other year. During the gas crisis, expensive gas pushed peak prices very high, while wind and solar still produced cheap hours, so daily spreads were very wide.
* **Revenue roughly halved in 2023**, reached its lowest in **2024**, and recovered slightly in **2025**.
* **Average above median in every year:** a minority of very profitable days lifts the total.

#### Revenue is concentrated in a few days

| Year | Revenue from best 10% of days | Share of annual revenue |
|---|---|---|
| 2022 | £21,736 | 27.8% |
| 2023 | £8,380 | 23.7% |
| 2024 | £7,762 | 25.3% |
| 2025 | £9,270 | 26.4% |

In every year, the most profitable 10% of days (about 36) delivered **about a quarter** of annual revenue, roughly 2.5 times an even share. This is consistent across all four years, so it is a structural feature of the market rather than only a crisis effect.

#### The most profitable days

| Rank | Day | Revenue | Charge (UTC) | Discharge (UTC) |
|---|---|---|---|---|
| 1 | 12 Dec 2022 | £2,410 | 02:00–03:00 | 16:00–17:00 |
| 2 | 24 Jan 2022 | £1,457 | 02:00–03:00 | 17:00–18:00 |
| 3 | 14 Jan 2022 | £1,390 | 02:00–03:00 | 17:00–18:00 |
| 4 | 17 Jan 2022 | £1,389 | 02:00–03:00 | 17:00–18:00 |
| 5 | 22 Jan 2025 | £1,248 | 03:00–04:00 | 17:00–18:00 |
| 6 | 28 Nov 2022 | £1,224 | 02:00–03:00 | 16:00–17:00 |
| 7 | 29 Nov 2022 | £1,146 | 02:00–03:00 | 16:00–17:00 |
| 8 | 18 Jul 2022 | £775 | 02:00–03:00 BST | 18:00–19:00 BST |
| 9 | 10 Jan 2025 | £738 | 00:00, 03:00 | 16:00–17:00 |
| 10 | 12 Dec 2024 | £655 | 02:00–03:00 | 16:00–17:00 |

* **Nine of ten are winter days** (late November to late January): overnight charging, discharge into the winter evening peak.
* **All ten have a positive charging cost.** The largest opportunities come from **scarcity at the evening peak**, not from negative prices overnight.
* **Extreme days continue after the crisis:** two in January 2025 and one in December 2024.
* **18 July 2022** coincides with the July 2022 heatwave. **12 December 2022** (the single best day, about 3% of 2022's revenue) coincides with a cold spell. *Both to be confirmed against temperature, wind and gas prices in the `analysis` table.*

Negative prices still matter: on 1 January 2022, for example, the charging cost was **−£53.09**, meaning the battery was paid to charge.

---

### 5. Strategy 2: fixed daily schedule (a realistic baseline)

#### Method

A real operator does not know the day's prices in advance. The simplest realistic strategy is a **fixed schedule**, the same hours every day, chosen from the average daily price shape (by London hour, 2022–2025):

* lowest average prices: **03:00 (£85.54)** and **04:00 (£86.74)**: charging hours
* highest average prices: **18:00 (£152.67)** and **17:00 (£146.42)**: discharging hours

Because the operator cannot know a day's prices, the schedule **trades every day**, including days where it loses money.

*Note on fairness:* the schedule was chosen using all four years and then tested on the same years, which gives it a small amount of hindsight. A stricter version would choose each year's schedule from earlier data only.

**Validation:** on 1 July 2025 the schedule charges at £72.97 and £77.41 and discharges at £113.28 and £150.82, giving **£82.03**, less than half the perfect-foresight £168.35, because that day's cheapest hours were at midday and its peak was at 19:00–20:00.

#### Results

| Strategy | Revenue 2022–2025 | Share of perfect foresight |
|---|---|---|
| Perfect foresight | £179,394 | 100% |
| Fixed schedule | **£132,827** | **74.0%** |

* The fixed schedule **lost money on 62 days (4%)**, when overnight prices were higher than the evening peak.
* With no information about the day ahead, it still captures about **three-quarters** of the maximum. The remaining **26% (about £46,600)** is the value of better information, i.e. the most a price forecast could add.

#### The fixed schedule gets worse every year

| Year | Perfect foresight | Fixed schedule | Capture rate |
|---|---|---|---|
| 2022 | £78,294 | £61,903 | **79.1%** |
| 2023 | £35,334 | £26,705 | **75.6%** |
| 2024 | £30,657 | £22,413 | **73.1%** |
| 2025 | £35,109 | £21,806 | **62.1%** |

* The capture rate **falls in every year**, from 79% to 62%.
* In **2025**, perfect-foresight revenue **rose** compared with 2024, but the fixed schedule earned **less**: the opportunities were there, but the simple night-to-evening rule missed more of them.
* **Working explanation (being tested, see section 7):** growing solar output is moving the cheapest hours from night to midday, which a night-charging schedule cannot use. 1 July 2025 is a clear example.
* **Implication:** a static trading rule is becoming less effective, and the value of a good price forecast is rising. The gap between the fixed schedule and perfect foresight grew from about 21% of revenue in 2022 to 38% in 2025.

---

### 6. Strategy 3: seasonal (monthly) daily schedule


#### Method

Monthly best charging times are a better estimation than a fixed schedule due to its flexibility, and it is still interpretable because there is a trend. Monthly best charging/discharging hours were found and calculated the yearly revenue.

* Each month had their best charging and discharging rates found by finding the most/least expensive mean monthly electricity price

* Merge the charge and discharge monthly time dataframe with the price dataframe to find the electricity price in these hours, for every day.

* Find the cost, income and revenue.

* Check the days where the number of days have negative profit : **5**.

#### The seasonal schedule results are stable

| Year | Perfect foresight | Seasonal schedule | Capture rate |
|---|---|---|---|
| 2023 | £35,334 | £30,152 | **85.3%** |
| 2024 | £30,657 | £25,842 | **84.3%** |
| 2025 | £35,109 | £29,317 | **83.5%** |

### 7. Limitations

* **Day-ahead arbitrage only.** GB batteries also earn from balancing services, frequency response and the capacity market, which are not modelled.
* **Hourly price resolution.** Both half-hours in an hour share one price, so within-hour opportunities are not captured.
* **Price-taker assumption.** The battery's own trading does not move prices. Reasonable for 1 MW, but not for the whole GB battery fleet.
* **No degradation, fees or network charges.** Revenue is gross arbitrage revenue, not profit.
* **One cycle per day.** Some real batteries cycle more than once on days with two peaks (morning and evening).
* **Perfect foresight is an upper bound**, not an achievable result. Realistic strategies should be judged against it.

---

### 7. Work in progress and next steps

* **Testing the solar explanation (in progress):** the perfect-foresight charging hours are being broken down by year, to measure the share of charging at midday (10:00–15:59) vs night (00:00–05:59). A rising midday share would confirm why the night schedule is falling behind.
* **A stricter fixed schedule:** choose each year's hours from the previous year only, to remove hindsight.
* **Model-based strategy:** once the group's price model produces forecasts (`datetime` and a predicted price), plug them into the same daily method: choose hours from the forecast, earn the actual prices, and compare the capture rate with the fixed schedule (74%) and perfect foresight (100%).
* **Linking revenue to market conditions:** join daily revenue to daily averages from the `analysis` table (residual demand, gas price, wind, solar, temperature) to show which conditions create the largest opportunities.
* **Sensitivity:** repeat with a 1-hour and a 4-hour battery, and with different efficiencies.
