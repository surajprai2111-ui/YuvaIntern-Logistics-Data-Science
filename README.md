# Logistics Data Science: Late Deliveries, Demand Forecasting and Network Optimization

Three questions about one supply chain, answered in Python:

1. **Why do orders arrive late?** Mostly because the delivery promise is too tight.
2. **How much will customers order next week?** A 4-week average predicted this better than my ML models.
3. **Which warehouses should run, and what does faster delivery cost?** In my model, reliable 5-day delivery costs 14.3% more per week.

I'm working on this as part of the six-week YuvaIntern Logistics Data Science Analyst internship. Weeks 1 to 4 are complete.

**Data:** [DataCo Smart Supply Chain](https://data.mendeley.com/datasets/8gx2fvg2k6/5), a public dataset with 180,519 order items from 65,752 orders.

**Tools:** Python, Pandas, NumPy, scikit-learn, PuLP, Matplotlib, Seaborn

## Results

### Week 2: Why are orders late?

57.3% of delivered orders arrived late, and most of those were only 1 or 2 days late. The cause was the shipping mode, not the destination.

| Shipping mode | Promised | Actual (average) | Late |
|---|---|---|---|
| First Class | 1 day | 2.0 days | 100% |
| Second Class | 2 days | 4.0 days | 80.0% |
| Same Day | 0 days | 0.48 days | 48.4% |
| Standard Class | 4 days | 3.99 days | 39.8% |

- Adding one day to every promise would cut late orders from **57.3% to 23.7%**. This is a what-if calculation on past orders.
- Second Class would still be 60.2% late, so it needs an operational fix too.

[Notebook](Week2_EDA/YuvaIntern_Week2_EDA_Logistics_.ipynb)

### Week 3: Can ML forecast weekly demand?

I used 142 full weeks of orders and tested on the last 26 weeks. Every feature uses past weeks only, to avoid data leakage.

| Method | MAE (units) | MAPE |
|---|---|---|
| **4-week moving average** | **94.5** | **3.82%** |
| Naive (same as last week) | 104.5 | 4.20% |
| Linear Regression (2 features) | 135.6 | 5.57% |
| Linear Regression (all features) | 159.3 | 6.53% |
| Random Forest | 195.8 | 8.04% |
| Decision Tree | 239.1 | 9.80% |

- **Why ML lost:** demand fell about 6% in 2017. The models had learned the old level and kept predicting it, while the average adjusted within a few weeks.
- **What it means for stock:** at a 95% service level, the average needs about 255 units of safety stock. The Random Forest needs about 518.

[Notebook](Week3_Demand_Forecasting/YuvaIntern_Week3_Demand_Forecasting_.ipynb) | [Report](Week3_Demand_Forecasting/Week3_Demand_Forecasting_Report_Suraj_Prakash_Rai.docx)

### Week 4: Which warehouses should run?

I built an optimization model in PuLP that picks from 5 possible warehouses to serve 5 markets. **Warehouse locations, capacities, costs and delivery speeds are my assumptions**, because the dataset doesn't include them. Demand comes from Week 3.

| Plan | Weekly cost | Warehouses | Units within 5 days |
|---|---|---|---|
| Open all 5, ship from the nearest | $23,080 | 5 | 93.2% |
| Cheapest network | $19,593 | 3 | 78.1% |
| **Cheapest with a 5-day promise** | **$22,391** | **4** | **98.6%** |

The promise means at least 80% of each market's units arrive within 5 days.

- The recommended plan is cheaper than opening all five warehouses, and faster.
- Rotterdam is the biggest risk. If it closes, weekly cost rises by 51.3%.

[Notebook](Week4_Supply_Chain_Optimization_/YuvaIntern_Week4_Supply_Chain_Optimization.ipynb) | [Report](Week4_Supply_Chain_Optimization_/Week4_Supply_Chain_Optimization_Report_Suraj_Prakash_Rai.docx)

### Week 1: Data cleaning

I checked for missing values, duplicates and date errors, then reduced 53 columns to the 29 needed for this work. All 180,519 rows were kept.

[Notebook](YuvaIntern_Week1_Data_Collection_and_Cleaning.ipynb) | [Report](YuvaIntern_Week1_Data_Collection_and_Cleaning_Report.docx)

## Limitations

- The dataset looks at least partly simulated. For example, late rates are almost the same in every market. The findings describe this dataset, not a real company.
- From October 2017 the way orders were recorded changes, so I left that period out of the forecasting.
- The forecast uses past demand only. Prices, promotions and holidays could improve it.
- The Week 4 costs need to be replaced with real ones before anyone acts on them.

## How to run

1. Download the main CSV and the data dictionary from the dataset link above.
2. Open the Week 1 notebook in Google Colab and run it. It creates `DataCo_Logistics_Cleaned_Week1.csv`.
3. Run the notebooks for Weeks 2 to 4 in order, uploading files when asked.

## Author

**Suraj Prakash Rai**, Data Science Intern

[LinkedIn](https://www.linkedin.com/in/suraj-prakash-rai/) | [GitHub](https://github.com/surajprai2111-ui)
