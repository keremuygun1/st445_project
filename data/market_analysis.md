
## Electricity Market Analysis

### 1. Purpose

This part of the project investigates the relationship between GB electricity price spreads and five market factors: gas prices, wind generation, solar generation, residual demand and temperature, from 2022 to 2025.

Building on the wider analysis of how energy market conditions influence electricity prices, this section looks at how strongly each factor is associated with daily price spreads using correlation analysis and multiple linear regression. It also examines the market conditions on days with unusually large price spreads.

### 2. Data

- **Source:** The combined `analysis` table in `data/processed/energy.db`, loaded using the project's `load_table()` function.
- **Coverage:** 70,128 half-hourly observations covering 2022–2025, aggregated into 1,461 days.
- **Variables:** Electricity prices, gas prices, wind generation, solar generation, residual demand and temperature.
- **Data preparation:** Market variables were converted into daily averages. The daily electricity price spread was calculated as the difference between the highest and lowest electricity price each day.

Electricity price spreads are measured in £/MWh.

Notebook: `data/notebooks/market_analysis.ipynb`

---

### 3. Correlation Analysis

Pearson correlation was used to measure the strength and direction of the relationship between each market variable and daily electricity price spreads.

#### Results

| Market variable | Correlation |
|---|---:|
| Gas prices | **+0.547** |
| Residual demand | +0.170 |
| Solar generation | −0.147 |
| Temperature | −0.084 |
| Wind generation | −0.050 |

Gas prices had the strongest positive correlation with daily electricity price spreads, while the other variables showed relatively weak relationships.

This suggests that higher gas prices tend to be associated with larger daily price spreads. However, correlation does not mean that one variable directly causes changes in another.

---

### 4. Multiple Linear Regression

#### Method

An Ordinary Least Squares (OLS) regression was used to examine how the market variables relate to daily electricity price spreads when considered together.

The model included gas prices, wind generation, solar generation, residual demand and temperature. It also accounted for differences between years using year fixed effects.

#### Results

The regression explained approximately **31.8% of the variation** in daily electricity price spreads (R² = 0.318).

| Variable | Coefficient | P-value |
|---|---:|---:|
| Gas prices | +14.447 | <0.001 |
| Wind generation | +0.0007 | 0.548 |
| Solar generation | −0.0050 | 0.069 |
| Residual demand | +0.0012 | 0.275 |

Gas prices remained positively associated with electricity price spreads even after accounting for the other market variables. The relationship was also statistically significant.

Wind generation, solar generation and residual demand were not statistically significant at the 5% level.

#### Effect of Extreme Price Days

To see how much unusually large price spreads influenced the results, the regression was repeated after excluding the highest 1% of daily spreads.

| Metric | Original model | Excluding top 1% |
|---|---:|---:|
| R² | 0.318 | **0.601** |
| Gas-price coefficient | 14.447 | 13.024 |
| Gas-price p-value | <0.001 | <0.001 |

After excluding extreme days, the model explained **60.1% of the variation** in daily price spreads, compared with 31.8% in the original model.

The gas-price coefficient fell slightly from 14.447 to 13.024 but remained positive and statistically significant.

This suggests that the relationship between gas prices and electricity price spreads is not driven entirely by extreme price events. It also shows that the model explains price spreads better on more typical days.

---

### 5. Extreme-Day Analysis

#### Method

The top **1% of days with the largest electricity price spreads** were classified as extreme days. This gave 15 extreme days between 2022 and 2025.

The average market conditions on these days were compared with the remaining 1,446 ordinary days to investigate what factors might be associated with unusually large price movements.

#### Results

| Variable | Extreme days | Ordinary days |
|---|---:|---:|
| Number of days | 15 | 1,446 |
| Average price spread (£/MWh) | 677.00 | 81.56 |
| Average gas-price value | 9.35 | 4.06 |
| Average wind generation (MW) | 2,845.54 | 7,449.49 |
| Average solar generation (MW) | 975.31 | 1,697.88 |
| Average residual demand (MW) | 29,102.44 | 18,771.41 |

The extreme days had average gas prices approximately **2.3 times higher** than ordinary days. Wind generation was **62% lower**, while solar generation was around **43% lower**.

Residual demand was also approximately **55% higher** on extreme days.

These findings suggest that the largest electricity price spreads tend to occur when gas prices are high, renewable generation is low and residual demand is high.

However, this does not mean these factors directly caused the price movements. There were also only 15 extreme days, so the findings should be interpreted with some caution.

---

### 6. Implications for Battery Trading

The results show that gas prices have the strongest relationship with daily electricity price spreads out of the variables considered.

The extreme-day analysis also suggests that periods of high gas prices, low renewable generation and high residual demand may create larger electricity price movements.

For battery operators, these conditions could create more valuable opportunities to charge when electricity is cheap and discharge when prices are higher.

However, a larger daily price spread does not necessarily mean higher battery revenue. The amount a battery can earn depends on when the price changes occur, alongside battery capacity, efficiency and charging and discharging constraints.

This analysis therefore complements the battery simulation by helping explain which market conditions are associated with potentially valuable trading opportunities.

---

### 7. Limitations

- **Correlation does not imply causation:** The analysis identifies relationships between market variables and price spreads, but does not prove that one directly causes the other.
- **Daily averages:** Using daily averages may hide important changes in electricity prices, demand and generation throughout the day.
- **Extreme days:** A small number of unusually large price spreads can have a significant effect on the regression results.
- **Other market factors:** Electricity prices can also be affected by power plant outages, interconnector flows and other market conditions not included in the model.
- **Battery revenue:** Daily price spreads indicate potential trading opportunities, but do not directly measure the revenue a battery could earn.

