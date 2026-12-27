# NSW Electricity Demand Forecaster

Forecasting hourly electricity demand in New South Wales from weather, time, public holiday and past demand data.

## Overview

Electricity demand in NSW changes with temperature, sunshine, time of day and the calendar. This project collects two years of real data, explores those patterns, and builds regression models to predict demand.

## Data

- **Demand:** AEMO (Australian Energy Market Operator), 5-minute NSW demand data for 2024–2025, resampled to hourly
- **Weather:** Open-Meteo API, hourly temperature, humidity, cloud cover and solar radiation for Sydney
- **Holidays:** NSW public holidays from the `holidays` Python package

## Approach

1. Downloaded and combined 24 monthly AEMO files and the weather data (`download_data.py`)
2. Cleaned the data, converted timestamps, and joined demand and weather into one hourly table
3. Dropped electricity price, since price is driven by demand (data leakage)
4. Engineered features: temperature², public holiday flag, hour of day, weekday
5. Added a lag feature: demand at the same hour one week earlier (always known at forecast time, so no leakage)
6. Trained on 2024 and tested on 2025 (a time-based split, so the model never sees the future)
7. Compared every model with a naive baseline: demand at the same hour one week earlier
8. Used feature importance and error analysis to find weak spots, then added cloud cover and solar radiation to fix them
9. Lightly tuned the best model, choosing settings on a validation set (Nov–Dec 2024) so the 2025 test data stayed unseen

## Results

Mean Absolute Error on 2025 test data:

| Model | Features | MAE |
|---|---|---|
| Naive baseline | same hour last week | 728 MW |
| Polynomial regression | temperature, temperature² | 1,134 MW |
| Multiple linear regression | + holiday,