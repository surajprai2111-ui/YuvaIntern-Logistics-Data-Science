# Week 3 – Demand Forecasting

Forecasting weekly units ordered for the DataCo supply chain dataset
(Jan 2015 – Sep 2017, 142 full weeks).

## What's inside
- `YuvaIntern_Week3_Demand_Forecasting.ipynb` – full notebook with outputs
- `figures_w3/` – all charts used in the report
- `Week3_Demand_Forecasting_Report_Suraj_Prakash_Rai.docx` – written report

## Approach
- Weekly demand built from the Week 1 cleaned file; data after Oct 2017 removed (recording change found in Week 2)
- Features: last 4 weeks, 4- and 12-week averages, recent variation, calendar fields (past data only, no leakage)
- Time-based split: last 26 weeks used as the test set
- Models: naive and 4-week moving average baselines, Linear Regression, Decision Tree, Random Forest
- Metrics: MAE, RMSE, MAPE, plus 5-fold time-series cross-validation

## Key results
| Model | MAE | MAPE |
|---|---|---|
| 4-week moving average | 94.5 | 3.82% |
| Linear Regression (2 features) | 135.6 | 5.57% |
| Random Forest | 195.8 | 8.04% |

- The simple moving average beat every ML model. Demand dropped ~6% in 2017,
  and the ML models kept predicting the old level they had learned.
- Safety stock at 95% service level: ~255 units (moving average) vs ~518 (Random Forest).

## How to run
Open the notebook in Google Colab and upload `DataCo_Logistics_Cleaned_Week1.csv`
(produced by the Week 1 notebook) when asked.
