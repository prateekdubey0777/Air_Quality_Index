# Estimating air quality from pollutant readings

[Explore the notebook](./PrateekDubey_Aqi_202401100400143.ipynb) · [Read the report](./Air%20Quality%20Index%20%28AQI%29%20Prediction%20Report.pdf) · [View the slides](./AQI%20Prediction%20Using%20Machine....pdf)

A random forest estimates daily Air Quality Index (AQI) from 11 pollutant measurements across Indian cities. The notebook compares the estimates with recorded AQI values on a held-out sample.

## Results from the saved run

| Test metric | Value |
| --- | ---: |
| R² | 0.95 |
| Mean squared error | 429.13 |
| Root mean squared error | ≈ 20.72 AQI points |

The model uses readings from the same day as the target. The random split measures performance on held-out rows. Forecasting future days or generalizing to unseen cities would require a time-based or city-based split.

## Reproduce the experiment

1. Open the notebook in Google Colab. It uses Colab’s file uploader, pandas, scikit-learn, Matplotlib and Seaborn.
2. Prepare a ZIP with `city_day.csv` at its root. The dataset is not bundled with this repository.
3. Run the cells and upload the ZIP when prompted. The last cell prints the metrics and plots predicted against recorded AQI.

### Required columns

| Group | CSV columns |
| --- | --- |
| Particles | `PM2.5`, `PM10` |
| Nitrogen compounds | `NO`, `NO2`, `NOx`, `NH3` |
| Other gases | `CO`, `SO2`, `O3` |
| Organic compounds | `Benzene`, `Toluene` |
| Target | `AQI` |

The notebook drops rows with missing values before selecting columns, splits the remaining data 80/20 with seed 42, and fits the scaler on the training set. The forest has no fixed seed, so scores can vary slightly between runs.
