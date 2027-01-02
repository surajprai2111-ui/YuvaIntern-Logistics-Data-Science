# Week 5 – Simulation and Scenario Analysis

Monte Carlo simulation of warehouse inventory for the DataCo supply chain,
using real daily demand (Apr–Sep 2017) with random demand and random supplier lead times.

## What's inside
- `YuvaIntern_Week5_Simulation_Scenario_Analysis.ipynb` – full notebook with outputs
- `figures_w5/` – all charts used in the report
- `Week5_Simulation_Scenario_Analysis_Report_Suraj_Prakash_Rai.docx` – written report

## Approach
- Day-by-day simulation of one year of warehouse stock (365 days)
- Random daily demand (mean 355.8, std 37.8 units) and random supplier lead time (14 ± 2 days)
- Reorder-point policy with EOQ order size (2,922 units)
- 8 scenarios × 200 simulated years each, with the same random seeds for a fair comparison
- Sensitivity test of safety stock (0–2,400 units) and a supplier-reliability stress test

## Key results
| Scenario | Fill rate | Avg yearly cost |
|---|---|---|
| Basic safety stock (Week 3 method) | 95.6% | $146,193 |
| Improved safety stock (baseline) | 99.7% | $83,264 |
| Peak +20%, policy not updated | 94.1% | $204,470 |
| Unreliable supplier | 93.0% | $207,719 |
| 14-day supplier shutdown | 97.9% | $117,007 |

- Covering supplier delays in the safety stock gives 99.7% fill rate at 43% lower cost.
- The lowest-cost safety stock found by simulation (1,200 units) matches the improved formula (1,193).

## How to run
Open the notebook in Google Colab and upload `DataCo_Logistics_Cleaned_Week1.csv`
(produced by the Week 1 notebook) when asked. It runs in under a minute.
