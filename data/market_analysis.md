## Electricty market analysis

## 1. Purpose

We are investigating the relationship between GB electricty price spreads and five market factors - gas prices, wind generation, solar generation, residual demand and temperature from 2022-2025.

After exploring how different energy market conditions are associated with daily electricty prices in GB from the 4 years. This part of the project shows how different market conditions are associated with daily electricty price spreads, and the strength of the relationship using correlation and multiple linear regression.

## 2. Data

- **Source:** The combined `analysis` table in `data/processed/energy.db`, loaded using the project's `load_table()` function.
- **Coverage:** 70,128 half-hourly observations covering 2022–2025, aggregated into 1,461 days.
- **Variables:** Electricity prices, gas prices, wind generation, solar generation, residual demand and temperature.
- **Data preparation:** Market variables were aggregated using daily averages. The daily electricity price spread was calculated as the maximum minus the minimum electricity price for each day.

The daily electricty price spreads are measured in £/MWh.

## 3. Correlation Analysis

Pearson correlation was used to measure the strenth and direction of the linear relationship between different market varibales and daily electricty price spreads.

#### Results

| Market variable | Correlation |
|---|---:|
| Gas prices | **+0.547** |
| Residual demand | +0.170 |
| Solar generation | −0.147 |
| Temperature | −0.084 |
| Wind generation | −0.050 |

Gas prices had the strongest positive correlation, while the others has weak positive or negative values. This suggests that higher gas prices tend to be associated with larger daily price spreads. However, correlation does not prove causation.

### 4. Multiple Linear Regression

#### Method

An Ordinary Least Squares (OLS) regression was used to investigate whether relationships remained after taking into account other market variables.
The model included gas prices, wind generation, solar generation, residual demand and temperature.


#### Results

The regression explained approximately **31.8% of the variation** in daily electricity price spreads (R² = 0.318).

| Variable | Coefficient | P-value |
|---|---:|---:|
| Gas prices | +14.447 | <0.001 |
| Wind generation | +0.0007 | 0.548 |
| Solar generation | −0.0050 | 0.069 |
| Residual demand | +0.0012 | 0.275 |

Gas prices remained positively and statistically significantly associated with electricity price spreads after controlling for the other variables.

Wind generation, solar generation and residual demand were not statistically significant at the 5% level.

#### Robustness Check

To examine the influence of extreme price events, the regression was repeated after excluding the highest 1% of daily electricity price spreads.
| Metric | Original model | Excluding top 1% |
|---|---:|---:|
| R² | 0.318 | **0.601** |
| Gas-price coefficient | 14.447 | 13.024 |
| Gas-price p-value | <0.001 | <0.001 |

The model explained substantially more variation when excluding extreme days. However, the gas-price coefficient remained positive and statistically significant.

This suggests that the relationship between gas prices and electricity price spreads was not jusst entirely by extreme observations.


### 5. Extreme-Day Analysis

#### Method

Extreme days were defined as the **top 1% of daily electricity price spreads**, corresponding to 15 days between 2022 and 2025.

Average market conditions on these days were compared with the remaining 1,446 ordinary days to investigate which factors are associated with unusually large price movements.

#### Results

| Variable | Extreme days | Ordinary days |
|---|---:|---:|
| Number of days | 15 | 1,446 |
| Average price spread (£/MWh) | 677.00 | 81.56 |
| Average gas-price value | 9.35 | 4.06 |
| Average wind generation (MW) | 2,845.54 | 7,449.49 |
| Average solar generation (MW) | 975.31 | 1,697.88 |
| Average residual demand (MW) | 29,102.44 | 18,771.41 |

The extreme days had average gas prices approximately **2.3 times higher** than ordinary days, while wind generation was approximately **62% lower**.

Solar generation was also approximately **43% lower**, while residual demand was **55% higher** on extreme days.

These results suggest that exceptionally large electricity price spreads are associated with a combination of **high gas prices, low renewable generation and high residual demand**.

This is relevant for battery trading because these market conditions may create larger price differences between charging and discharging periods. However, the analysis identifies associations rather than causal relationships, and the extreme category contains only 15 days.


### 6. Implications for Battery Trading


### 6. Implications for Battery Trading

The correlation and regression analyses identify gas prices as the strongest market variable associated with daily electricity price spreads.

The extreme-day analysis also shows that unusually large price spreads are associated with lower wind and solar generation and higher residual demand.

These findings suggest that battery trading opportunities may be particularly valuable during periods of high generation costs and limited renewable output.

However, larger daily price spreads do not necessarily translate into higher battery revenue. The achievable revenue depends on the timing of electricity prices, battery efficiency, storage capacity and charging/discharging constraints.

The findings therefore complement the battery arbitrage simulation by providing insight into the market conditions associated with potentially valuable trading opportunities.

### 7. Limitations

- **Correlation does not imply causation.** The results identify statistical associations rather than causal relationships.
- **Daily aggregation:** Daily averages may conceal important hourly changes in generation, demand and electricity prices.
- **Extreme observations:** A small number of unusually large price spreads can substantially influence regression results.
- **Other market factors:** Electricity prices may also be affected by power plant outages, interconnector flows and market constraints not explicitly included in the regression.
- **Battery revenue:** Daily price spreads measure potential price differences, not the actual revenue achievable by a battery.

