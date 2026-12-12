
# Random Forest Battery Trading Backtest (2025)

## 1. Purpose

This analysis looks at whether using random forest electricity price forecasts can improve battery trading revenue compared with simple fixed and seasonal trading strategies.

The random forest models were built in `feature_columns.ipynb`. I used their 2025 predictions to simulate battery trading in `battery_rf_backtest.ipynb`.

## 2. Data and Method

- Training data: 2022–2024
- Testing data: 2025 (8,760 hourly observations)
- Data: GB electricity prices and random forest price predictions
- Models: Original random forest and tuned random forest

The battery assumptions were kept the same as the main battery simulation:

- Battery power: 1 MW
- Battery capacity: 2 MWh
- Efficiency: 88%
- Maximum one full cycle per day

For each day, the battery uses the predicted prices to choose the two cheapest hours to charge and the two most expensive hours to discharge.

Charging must happen before discharging. The actual electricity prices are then used to calculate the revenue.

## 3. Results

### Annual Revenue (2025)

| Strategy | Revenue (£/MW) | Capture Rate |
|---|---:|---:|
| Perfect foresight | £35,109 | 100% |
| Original random forest | £30,050 | 85.6% |
| Seasonal schedule | £29,317 | 83.5% |
| Tuned random forest | £28,183 | 80.3% |
| Fixed schedule | £21,806 | 62.1% |

The original random forest performed best out of the strategies that did not use perfect foresight.

It generated around £8,244 more than the fixed schedule and £733 more than the seasonal schedule.

### Daily Financial Performance

| Metric | Original RF | Tuned RF |
|---|---:|---:|
| Average daily revenue | £82.33 | £77.21 |
| Standard deviation | £76.11 | £59.67 |
| Loss-making days | 2 | 2 |
| Best day | £885.64 | £736.08 |
| Worst day | -£27.79 | -£27.79 |
| Revenue-to-volatility ratio | 1.082 | 1.294 |

The original random forest generated more revenue overall, but the tuned model had lower daily revenue volatility.

The tuned model also had a higher revenue-to-volatility ratio, suggesting it produced more consistent revenue relative to its variability.

## 4. Interpretation

The original random forest generated the highest revenue of the two forecasting models, even though the tuned model had slightly better electricity price forecasting accuracy.

This shows that a model with lower forecasting error does not necessarily generate more trading revenue.

The tuned model produced lower but more consistent daily revenue, while the original model captured some larger trading opportunities.

## 5. Limitations

- The models use historical market variables such as demand, generation and temperature. Some of this information may not have been available before trading, which could introduce look-ahead bias.
- Revenue is calculated using historical electricity prices and does not represent guaranteed future performance.
- The simulation excludes battery degradation, transaction fees and network charges.
- Only one battery cycle per day is considered.
- Perfect foresight is a theoretical upper limit.

## 6. Conclusion

The random forest models were able to identify profitable battery trading opportunities in the 2025 simulation.

The original model captured 85.6% of perfect-foresight revenue and outperformed both the fixed and seasonal schedules.

However, the tuned model had more consistent daily revenue.

Overall, the results suggest that random forest price forecasts could improve battery trading decisions, although more realistic forecast inputs would be needed to test actual day-ahead trading performance.
