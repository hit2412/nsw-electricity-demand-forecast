# NSW Electricity Demand Forecaster

Forecasting hourly electricity demand in New South Wales from weather, time and public holiday data.

## Overview

Electricity demand in NSW changes with temperature, time of day and the calendar. This project collects two years of real data, explores those patterns, and builds regression models to predict demand.

## Data

- **Demand:** AEMO (Australian Energy Market Operator), 5-minute NSW demand data for 2024–2025, resampled to hourly
- **Weather:** Open-Meteo API, hourly temperature and humidity for Sydney
- **Holidays:** NSW public holidays from the `holidays` Python package

## Approach

1. Downloaded and combined 24 monthly AEMO files and the weather data (`download_data.py`)
2. Cleaned the data, converted timestamps, and joined demand and weather into one hourly table
3. Dropped electricity price, since price is driven by demand (data leakage)
4. Engineered features: temperature², public holiday flag, hour of day, weekday
5. Trained on 2024 and tested on 2025 (a time-based split, so the model never sees the future)
6. Compared every model against a naive baseline: demand at the same hour one week earlier

## Results

Mean Absolute Error on 2025 test data:

| Model | Features | MAE |
|---|---|---|
| Naive baseline | same hour last week | 728 MW |
| Polynomial regression | temperature, temperature² | 1,134 MW |
| Multiple linear regression | + holiday, weekday, hour | 950 MW |
| Random forest | same 5 features | 642 MW |
| Gradient boosting | same 5 features | **597 MW** |

Gradient boosting is the best model: 37% more accurate than linear regression and 18% better than the naive baseline. Only the tree-based models beat the baseline, because they can learn non-linear patterns like the evening peak.

## Key findings

- Demand vs temperature is U-shaped: heating in winter, cooling in summer
- Demand peaks around 6pm and dips at midday because of rooftop solar
- NSW winter peaks are higher than summer peaks

## Limitations

- Sydney weather is used as a proxy for all of NSW
- Linear regression treats hour of day as a straight line, so it can't fully capture the daily demand curve
- Tree-based models can't predict beyond the range seen in training, so record heatwaves may be underpredicted

## Next steps

- Lag features (past demand), with a leakage check
- Error analysis on peak hours and heatwaves
- Feature importance

## Project structure

    download_data.py              # downloads AEMO and weather data
    notebooks/
      01_data_exploration.ipynb   # cleaning, joining, feature engineering, charts
      02_model.ipynb              # models and evaluation

## How to run

    pip install pandas matplotlib scikit-learn requests holidays jupyter
    python download_data.py

Then run the notebooks in order.