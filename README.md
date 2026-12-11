# Retail Demand Forecasting

90-day daily sales forecasts for 500 store-item combinations, built the way it's done in practice:
baselines first, one global model for all series, and time-based validation.

**Tools:** Python, scikit-learn (HistGradientBoosting with Poisson loss), pandas, matplotlib

## Approach
- **EDA:** trend, weekday and yearly seasonality.
- **Baselines:** last value, same day last year, store-item-weekday average. A model has to beat these to be worth anything.
- **Features:** calendar (weekday, month, day of year), lags of 91+ days (we forecast 90 days ahead, so shorter lags
  would leak future data), rolling means/std, store-item-weekday mean computed only from the training period.
- **One global gradient boosting model** across all 500 series.
- **Rolling-origin validation:** 3 consecutive 90-day folds; metrics SMAPE and MAE.

## Data
Kaggle "Store Item Demand Forecasting Challenge" - https://www.kaggle.com/competitions/demand-forecasting-kernels-only
Save `train.csv` in `data/raw/`.

## Results
<!-- paste the main tables / charts from your run here (reports/figures has the saved charts) -->

## Next steps
Holiday calendar, price/promotion data, and quantile forecasts (prediction intervals) for safety-stock planning.

## Run
```python
!git clone https://github.com/spchandankandikattu/retail-demand-forecasting.git
%cd retail-demand-forecasting
!pip install -q -r requirements.txt
```

## Author

**S P Chandan Kandikattu** - [LinkedIn](https://www.linkedin.com/in/<your-profile>)
