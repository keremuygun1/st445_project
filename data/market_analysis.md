

# GB Electricity Market Analysis (2022–2025)

## 1. Overview

This analysis looks at how gas prices, residual demand, renewable generation and weather influence daily electricity price spreads in Great Britain between 2022 and 2025.

The aim is to understand which market conditions are associated with larger electricity price spreads and how these relate to battery trading opportunities.

The analysis covers three main areas:

1. Understanding the drivers of daily electricity price spreads.
2. Using regression models to explain and predict spreads.
3. Investigating how spreads relate to simulated battery trading revenue.

## 2. Data and Preparation

The dataset contains 70,128 half-hourly observations from 2022 to 2025, with 45 columns covering electricity prices, demand, generation, gas prices and weather.

The half-hourly data was grouped into 1,461 daily observations using London time.

### Daily Price Spread

The daily price spread measures the difference between the highest and lowest electricity prices each day.

**Daily spread = Maximum price − Minimum price**

This is important for battery trading because batteries can charge when electricity is cheap and discharge when prices are higher.

### Explanatory Variables

We created daily variables to investigate what influences these price spreads.

| Variable | Description |
|---|---|
| Gas price | Daily gas price (£/MWh) |
| Maximum residual demand | Highest residual demand during the day (MW) |
| Residual demand range | Maximum minus minimum residual demand (MW) |
| Solar generation | Average daily solar generation (MW) |
| Minimum wind | Lowest wind generation during the day (MW) |
| Temperature | Average daily temperature (°C) |

Rather than only using average residual demand, we included the maximum and daily range to capture changes in demand throughout the day.

## 3. Correlation Analysis

We first calculated correlations between the market variables and daily electricity price spreads.

| Variable | Correlation with spread |
|---|---:|
| Gas price | 0.547 |
| Maximum residual demand | 0.212 |
| Residual demand range | 0.194 |
| Average residual demand | 0.170 |
| Solar generation | -0.147 |
| Minimum wind | -0.043 |

Gas prices had the strongest positive correlation with daily spreads.

Maximum residual demand and residual demand range were also positively correlated with spreads. This suggests that changes in demand throughout the day may be more useful than simply looking at average demand.

Wind and solar had weaker negative correlations.

These are simple relationships and do not account for the influence of other variables.

## 4. Regression Analysis

We used Ordinary Least Squares (OLS) regression to investigate which factors explain daily electricity price spreads.

The original spread distribution was heavily right-skewed because a few days had exceptionally large spreads.

To reduce the influence of these extreme values, we used:

**log_spread = log(1 + daily spread)**

We then developed two regression models.

### Model 1 — Gas Prices and Residual Demand

The first model included:

- Gas prices
- Maximum residual demand
- Residual demand range

**Results:**

| Metric | Result |
|---|---:|
| R² | 0.522 |
| Adjusted R² | 0.521 |

Model 1 explained approximately 52.2% of the variation in log-transformed daily electricity price spreads.

Gas prices and residual demand range had statistically significant positive relationships with spreads.

Maximum residual demand had a significant negative coefficient after controlling for the other variables. This may reflect overlap between the residual demand variables and should be interpreted carefully.

### Model 2 — Adding Renewables and Weather

Model 2 added:

- Solar generation
- Minimum wind generation
- Temperature

**Results:**

| Metric | Model 1 | Model 2 |
|---|---:|---:|
| R² | 0.522 | 0.533 |
| Adjusted R² | 0.521 | 0.531 |

Adding renewable generation and temperature only slightly improved the model.

Gas prices, residual demand range and temperature were statistically significant in Model 2.

Solar and minimum wind generation were not statistically significant after accounting for the other variables.

This does not mean renewables have no influence on electricity prices. Some effects may already be captured by residual demand, while daily averages may hide important changes throughout the day.

Both models used HAC robust standard errors to account for possible autocorrelation and heteroskedasticity.

## 5. Testing the Regression Models

We then tested whether the regression models could predict daily electricity price spreads using data they had not been trained on.

The data was split into:

- **Training:** 2022–2024 (1,096 days)
- **Testing:** 2025 (365 days)

Both models were trained using 2022–2024 and evaluated against actual 2025 daily spreads.

### Results

| Metric | Model 1 | Model 2 |
|---|---:|---:|
| Training R² | 0.565 | 0.576 |
| 2025 MAE (£/MWh) | 22.03 | 22.12 |
| 2025 RMSE (£/MWh) | 54.85 | 54.94 |

MAE measures the average prediction error, while RMSE gives greater weight to larger errors.

Model 2 explained slightly more variation in the training data, but Model 1 performed marginally better on the 2025 test data.

This suggests that adding more variables does not necessarily improve predictive performance.

The models used actual daily market conditions as inputs, so this is a retrospective prediction exercise rather than a genuine day-ahead forecast.

## 6. Extreme Price Spread Days

We also investigated the days with the largest daily electricity price spreads.

Extreme days were defined as the top 1% of spreads across 2022–2025.

To account for seasonal differences, we compared extreme days occurring in December, January and February with ordinary days from those same months.

There were eight extreme days in this winter comparison.

### Results

| Variable | Ordinary winter days | Extreme winter days |
|---|---:|---:|
| Daily spread (£/MWh) | 86.41 | 821.60 |
| Gas price (£/MWh) | 45.43 | 62.54 |
| Minimum wind (MW) | 7,154 | 1,112 |
| Maximum residual demand (MW) | 29,264 | 42,048 |
| Temperature (°C) | 5.29 | 1.59 |

Extreme winter days had:

- Higher gas prices.
- Much lower minimum wind generation.
- Higher maximum residual demand.
- Lower temperatures.

These results suggest that high demand, low wind generation and expensive gas are associated with unusually large electricity price spreads.

However, the comparison only contains eight extreme winter days, so the findings are descriptive rather than evidence of causation.

## 7. Battery Trading Opportunities

To connect the market analysis to battery trading, we used the daily revenue results from the battery simulation.

We compared two strategies:

- **Main strategy:** The simulated battery strategy using more favourable charging and discharging periods.
- **Fixed strategy:** A strategy following a fixed charging and discharging schedule.

### Battery Revenue Results (2022–2025)

| Metric | Revenue |
|---|---:|
| Main strategy | £179,394 |
| Fixed strategy | £132,827 |
| Additional revenue | £46,567 |
| Average additional daily revenue | £31.87 |

The main strategy generated approximately 35% more simulated revenue than the fixed-schedule strategy.

This shows the potential value of choosing more favourable charging and discharging periods.

However, these are simulated revenues, not necessarily net profits after operating costs.

### Price Spreads and Battery Revenue

We calculated correlations between daily market conditions and simulated battery revenue.

| Variable | Correlation with battery revenue |
|---|---:|
| Daily price spread | 0.985 |
| Gas price | 0.488 |
| Residual demand range | 0.199 |
| Maximum residual demand | 0.179 |
| Solar generation | -0.123 |
| Minimum wind | -0.005 |

Daily electricity price spreads had a very strong positive correlation with simulated battery revenue.

This is expected because batteries benefit from differences between charging and discharging prices. The relationship is partly mechanical because the same electricity prices are used to calculate both spreads and simulated revenue.

Gas prices and residual demand range also had positive correlations with battery revenue.

This links the regression findings to battery trading: market conditions associated with larger electricity price spreads are also associated with higher simulated battery revenue.

## 8. Conclusion

The analysis found that gas prices and intraday residual demand variation are important indicators of daily electricity price spreads in Great Britain.

The two regression models explained approximately 52–53% of the variation in log-transformed daily spreads. Adding renewables and weather slightly improved the historical fit, but did not improve prediction accuracy on the 2025 test data.

Extreme winter price-spread days were associated with higher gas prices, lower wind generation and higher residual demand.

Finally, larger daily electricity price spreads were strongly associated with higher simulated battery trading revenue. The main battery strategy generated approximately £46,567 more revenue than the fixed-schedule strategy across 2022–2025.

Overall, the results suggest that understanding gas prices and changes in residual demand can help identify market conditions associated with larger electricity price spreads and potentially more valuable battery trading opportunities.

## 9. Limitations

There are several limitations to consider:

- Correlation and regression identify statistical relationships, not causation.
- Daily averages may hide important half-hourly changes in renewable generation and demand.
- The regression models use observed daily market conditions rather than information necessarily available before trading.
- Extreme winter days represent a small sample.
- The battery results are simulated and may not include all real-world costs and operational constraints.
- The strong relationship between spreads and revenue is partly expected because both are calculated using the same electricity prices.

