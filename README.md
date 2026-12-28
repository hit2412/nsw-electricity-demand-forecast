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
| Multiple linear regression | + holiday, weekday, hour | 950 MW |
| Random forest | same 5 features | 642 MW |
| Gradient boosting | same 5 features | 597 MW |
| Gradient boosting | 5 features + last week | 523 MW |
| Gradient boosting | + cloud cover, solar radiation | 415 MW |
| Tuned gradient boosting | same 8 features | **411 MW** |

The best model is tuned gradient boosting with 8 features: 44% better than the naive baseline and 57% more accurate than linear regression.

### What made the difference

| Change | Error reduction |
|---|---|
| Adding last week's demand | −74 MW |
| Adding cloud cover and solar radiation | −108 MW |
| Tuning the model settings | −4 MW |

Good features mattered far more than tuning.

### Model 7 (default settings), three ways

| Metric | Value | What it means |
|---|---|---|
| MAE | 415 MW | The typical miss in an hour |
| RMSE | 590 MW | Like MAE, but big misses count more |
| Percentage error (MAPE) | 5.9% | On average, within about 6% of real demand |

RMSE is about 40% higher than MAE. A histogram of the errors shows why: most hours have small misses, with a thin tail of bigger ones, mostly at midday and on public holidays.

## Feature importance

![Feature importance](images/feature_importance.png)

Measured on the 6-feature model with permutation importance (how much worse the MAE gets when a feature is shuffled):

- **Last week's demand** matters most (~460 MW), then **temperature** and **hour of day** (~350 MW each)
- **Temperature²** adds almost nothing to gradient boosting. It was essential for linear regression, but trees can learn the U-shape from temperature directly

## Error analysis

- With 6 features, errors were lowest at night (~200 MW) and highest at **midday, 10am–3pm (~900–960 MW)**
- Likely cause: rooftop solar. Midday grid demand depends on how sunny it is, and the model only knew temperature
- After adding cloud cover and solar radiation, **midday errors dropped to ~600–700 MW**, while night errors stayed the same, which confirms solar was the cause
- Public holidays: **815 MW** error vs **514 MW** on normal days, since holidays are rare in the training data

## Key findings

- Demand vs temperature is U-shaped: heating in winter, cooling in summer
- Demand peaks around 6pm and dips at midday because of rooftop solar
- NSW winter peaks are higher than summer peaks
- Sunshine matters as much as temperature for midday demand

## Limitations

- One Sydney weather location is used for all of NSW, so sunshine across the state is only partly captured. Midday is still the hardest time to predict
- Tree-based models can't predict beyond the range seen in training, so record heatwaves may be underpredicted
- Holidays are rare (about 11 a year), so the model has few examples to learn from

## Next steps

- Try weather from several NSW locations
- Try humidity as an extra feature
- Build a small app so people can try the model

## Project structure

    download_data.py              # downloads AEMO and weather data
    requirements.txt              # Python libraries needed
    images/                       # charts used in this README
    notebooks/
      01_data_exploration.ipynb   # cleaning, joining, feature engineering, charts
      02_model.ipynb              # models and evaluation

## How to run

    pip install -r requirements.txt
    python download_data.py

Then run the notebooks in order.