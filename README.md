# NSW Electricity Demand Forecaster

Forecasting hourly electricity demand in New South Wales from weather, time, public holiday and past demand data.

## Overview

Electricity demand in NSW changes with temperature, time of day and the calendar. This project collects two years of real data, explores those patterns, and builds regression models to predict demand.

## Data

- **Demand:** AEMO (Australian Energy Market Operator), 5-minute NSW demand data for 2024–2025, resampled to hourly.
- **Weather:** Open-Meteo API, hourly temperature and humidity for Sydney.
- **Holidays:** NSW public holidays from the `holidays` Python package.

## Approach

1. Downloaded and combined 24 monthly AEMO files and the weather data (`download_data.py`).
2. Cleaned the data, converted timestamps, and joined demand and weather into one hourly table.
3. Dropped electricity price, since price is driven by demand (data leakage).
4. Engineered features: temperature², public holiday flag, hour of day and weekday.
5. Added a lag feature: demand at the same hour one week earlier (always known at forecast time, so no leakage).
6. Trained on 2024 and tested on 2025 (a time-based split, so the model never sees the future).
7. Compared every model with a naive baseline: demand at the same hour one week earlier.
8. Used permutation importance to identify which features contribute most to the best gradient boosting model.

## Results

Mean Absolute Error (MAE) on 2025 test data:

| Model | Features | MAE |
|---|---|---|
| Naive baseline | Same hour last week | 728 MW |
| Polynomial regression | Temperature, temperature² | 1,134 MW |
| Multiple linear regression | + holiday, weekday, hour | 950 MW |
| Random forest | Same 5 features | 642 MW |
| Gradient boosting | Same 5 features | 597 MW |
| Gradient boosting | 5 features + last week | **523 MW** |

Gradient boosting with the last-week lag feature is the best model: 28% better than the naive baseline and 45% more accurate than linear regression.

Adding last week's demand cut the error by 12%. Only the tree-based models beat the baseline, because they can learn non-linear patterns like the evening peak.

## Key findings

- Demand vs temperature is U-shaped: heating in winter, cooling in summer.
- Demand peaks around 6pm and dips at midday because of rooftop solar.
- NSW winter peaks are higher than summer peaks.
- The best model follows normal days well but underpredicts daily peaks and struggles on public holidays.
- Historical demand from the same hour last week is the most important feature in the best model.
- Temperature and hour of day are also major contributors to predictions.
- Weekday and public holiday features have relatively low permutation importance.
- Temperature squared adds almost no additional predictive value according to the permutation importance results.

## Feature Importance

Permutation importance was used to understand how much the model relies on each feature.

The method works by randomly shuffling one feature at a time and measuring how much the model's Mean Absolute Error increases.

The larger the increase in error, the more important that feature is to the model's predictions.

The results showed:

1. **last_week:** Most important feature. Previous week's demand provides a strong signal for predicting current demand.
2. **temperature_2m:** Temperature has a significant influence on electricity demand.
3. **hour:** Time of day is another major contributor, reflecting daily consumption patterns.
4. **weekday:** Relatively small contribution.
5. **is_holiday:** Low importance in this model.
6. **temp_squared:** Almost no additional contribution.

These results show that historical demand, weather and time of day account for most of the predictive signal.

Feature importance measures model reliance, not causation. A low importance score does not necessarily mean a feature has no real-world influence.

## Limitations

- Sydney weather is used as a proxy for all of NSW.
- Linear regression treats hour of day as a straight line, so it can't capture the daily demand curve.
- Tree-based models can't predict beyond the range seen in training, so record heatwaves may be underpredicted.
- Holidays are rare (about 11 a year), so the model has few examples to learn from.
- Permutation importance can be affected by correlations between features.

## Next steps

- Error analysis on peak hours, holidays and heatwaves.
- Try humidity as an extra feature.
- Explore additional lag features and rolling demand averages.
- Investigate ways to improve predictions during unusual demand peaks.

## Project structure

    download_data.py              # downloads AEMO and weather data
    notebooks/
      01_data_exploration.ipynb   # cleaning, joining, feature engineering, charts
      02_model.ipynb              # models, evaluation and feature importance

## How to run

    pip install pandas matplotlib scikit-learn requests holidays jupyter
    python download_data.py

Then run the notebooks in order.
