## Sales Forecasting with Python (Superstore Data)

Monthly sales forecasting using a naive baseline, SARIMAX, and Prophet, evaluated with RMSE and MAPE.

## Objective
Forecast monthly retail sales and test whether statistical models can beat a simple baseline, using standard forecast accuracy metrics.

## Data
- Superstore Sales dataset from Kaggle (9,994 transactions, 2014-2017)
- Source: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- Transactions were aggregated into 48 monthly sales values.

## Method
1. **Data cleaning (pandas):** removed duplicate rows and converted order dates to a proper date format.
2. **Aggregation:** summed daily orders into total monthly sales.
3. **Train/test split:** the first 42 months for training, the last 6 months for testing.
4. **Baseline:** a naive forecast where each month equals the previous month's value.
5. **SARIMAX (statsmodels):** seasonal ARIMA with order (1,1,1) and seasonal order (1,1,0,12).
6. **Prophet:** trained with yearly seasonality enabled.
7. **Evaluation:** RMSE and MAPE on the 6-month test set (scikit-learn).

## Results

| Model | RMSE | MAPE |
|---|---|---|
| Baseline (last month's value) | 34,717 | 32.8% |
| SARIMAX | 16,818 | 18.2% |
| Prophet | 18,023 | 17.0% |

## Key Findings
- Both models cut forecast error by roughly half compared with the baseline.
- SARIMAX had the lowest RMSE, so it made fewer large misses.
- Prophet had the lowest MAPE, so its average percentage error was slightly smaller.
- Neither model is clearly better; the choice depends on whether large misses or average percentage error matter more.

## Limitations
- The dataset has only 48 months, and the test set is 6 months, so results are indicative, not definitive.
- Model settings were not tuned extensively.
- The data is a practice retail dataset, not live company data.

## Tools
Python, pandas, NumPy, statsmodels, Prophet, scikit-learn, Matplotlib, Google Colab

## Repository Contents
- `Sales_Forecasting_Superstore.ipynb`: full notebook with code, charts, and outputs

## How to Run
1. Download the dataset from the Kaggle link above.
2. Open the notebook in Google Colab and upload the CSV file.
3. Run all cells in order (Runtime, then Run all).
