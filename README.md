# Sales Forecasting with Python (Superstore Data)

## Objective
Forecast monthly sales for a retail store and compare a statistical model against a simple baseline.

## Data
Superstore Sales dataset from Kaggle (9,994 transactions, 2014-2017), aggregated into 48 monthly sales values.
Source: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## Method
1. Cleaned the data with pandas: removed duplicates and converted dates.
2. Aggregated daily orders into monthly sales.
3. Split the data: first 42 months for training, last 6 months for testing.
4. Built a naive baseline (next month = last month).
5. Built a SARIMAX model with statsmodels (order=(1,1,1), seasonal_order=(1,1,0,12)).
6. Evaluated both with RMSE and MAPE (scikit-learn).

## Results
| Model | RMSE | MAPE |
|---|---|---|
| Baseline | 34,717 | 32.8% |
| SARIMAX | 16,818 | 18.2% |

SARIMAX reduced RMSE by about 52% and MAPE by about 14.6 percentage points versus the baseline.

## Limitations
Only 48 months of data and a 6-month test set, so results are indicative, not definitive.

## Tools
Python, pandas, NumPy, statsmodels, scikit-learn, Matplotlib
