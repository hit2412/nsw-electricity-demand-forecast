# NSW Electricity Demand Forecaster

Forecasting hourly electricity demand in New South Wales from weather, time, public holiday and past demand data.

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
5. Added a lag feature: demand at the same hour one week earlier (always known at forecast time, so no leakage)
6. Trained on 2024 and tested on 2025 (a time-based split, so the model never sees the future)
7. Compared every model with a naive baseline: demand at the same hour one week earlier
8. Analysed the best model with feature importance and error analysis

## Results

Mean Absolute Error on 2025 test data:

| Model | Features | MAE |
|---|---|---|
| Naive baseline | same hour last week | 728 MW |
| Polynomial regression | temperature, temperature² | 1,134 MW |
| Multiple linear regression | + holiday, weekday, hour | 950 MW |
| Random forest | same 5 features | 642 MW |
| Gradient boosting | same 5 features | 597 MW |
| Gradient boosting | 5 features + last week | **523 MW** |

Gradient boosting with the last-week lag feature is the best model: 28% better than the naive baseline and 45% more accurate than linear regression. Only the tree-based models beat the baseline, because they can learn non-linear patterns.

## Feature importance

Measured with permutation importance (how much worse the MAE gets when a feature is shuffled):

- **Last week's demand** matters most (~460 MW), then **temperature** and **hour of day** (~350 MW each)
- **Temperature²** adds almost nothing to gradient boosting. It was essential for linear regression, but trees can learn the U-shape from temperature directly

## Error analysis

- Errors are lowest at night (~200 MW) and highest at **midday, 10am–3pm (~900–960 MW)**
- Likely cause: rooftop solar. Midday grid demand depends on how sunny it is, and the model only knows temperature, not cloud cover
- Public holidays: **815 MW** error vs **514 MW** on normal days, since holidays are rare in the training data

## Key findings

- Demand vs temperature is U-shaped: heating in winter, cooling in summer
- Demand peaks around 6pm and dips at midday because of rooftop solar
- NSW winter peaks are higher than summer peaks

## Limitations

- Sydney weather is used as a proxy for all of NSW
- No sunshine or cloud cover data, which hurts midday predictions
- Tree-based models can't predict beyond the range seen in training, so record heatwaves may be underpredicted
- Holidays are rare (about 11 a year), so the model has few examples to learn from

## Next steps

- Add cloud cover or solar radiation from Open-Meteo, to improve midday predictions
- Try humidity as an extra feature

## Project structure

    download_data.py              # downloads AEMO and weather data
    notebooks/
      01_data_exploration.ipynb   # cleaning, joining, feature engineering, charts
      02_model.ipynb              # models and evaluation

## How to run

    pip install pandas matplotlib scikit-learn requests holidays jupyter
    python download_data.py

Then run the notebooks in order.