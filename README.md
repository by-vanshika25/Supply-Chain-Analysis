# Supply-Chain-Analysis
📦 Supply Chain Analysis using Python

# 🔍 Project Overview
This project analyzes **1.7 lakh+ orders** of a global e-commerce company to understand **late deliveries** and how they relate to **profit**.

# ❓ Problem Statement
More than half of the orders are delivered late. The goal of this project is to find:
- How many orders are late, and by how many days
- Whether delays affect profit
- Which factors (shipping mode, region, customer segment, time) are linked to delays

# 📁 Dataset
| Detail | Value |
|---|---|
| Name | DataCo Smart Supply Chain Dataset (Kaggle) |
| Original size | 1,80,519 rows × 53 columns |
| After cleaning | 1,72,765 rows × 20 columns |
| Time period | January 2015 – January 2018 |

# 🛠️ Tools Used
Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

 ⚙️ Project Steps
1. Data Understanding** – checked shape, data types, missing values and duplicates
2. Data Cleaning** – removed empty, repeated and sensitive columns (email, password), removed cancelled orders, converted date columns
3. Feature Engineering** – created `Delay`, `Is_Delay`, `Order Month`, `Day`, `Hour` and `Profitability Flag`
4. KPI Calculation** – late delivery %, profit and delay metrics
5. Profit vs Delay Analysis** – compared profit at each delay level
6. Bottleneck Detection** – delay % by region, segment, shipping mode, order status, payment type and department
7. Root Cause Analysis** – top delay drivers within one region
8. Time-Based Analysis** – delay % by month, day of week and hour

# 📊 Key KPIs
| KPI | Value |
|---|---|
| Total Orders | 1,72,765 |
| Late Deliveries | 94,523 |
| Late Delivery % | 54.71% |
| On-Time / Early Delivery % | 45.29% |
| 90th Percentile Delay | 3 days |
| Gross Profit (profitable orders only) | $7.5M |
| Net Profit from Delayed Orders | $2.1M |
| Loss from Delayed Orders (loss-making ones) | $2.1M |
| Loss-making Orders | 18.7% of all orders |

> Gross profit counts only profitable orders. Net profit of delayed orders = their profits minus their losses.

 💡 Key Insights
- 54.7% of orders were delivered late**, but most of them were only 1–2 days late.
- Average profit per order stayed about $20–23** at every delay level, so delay did not clearly reduce per-order profit.
- Shipping Mode** showed the biggest difference in delay %, with First Class and Second Class having the highest delay rates.
- Regions, customer segments, departments, months, days and hours** all showed very similar delay % (about 54–56%), so delay is a **company-wide pattern**.
- 18.7% of all orders were loss-making** (32,295 orders).

 ⚠️ Limitations
- The analysis shows **patterns and relationships**, not proven causes.
- The dataset is a public sample, so results may differ from a real company.

 ▶️ How to Run This Project
1. Download `DataCoSupplyChainDataset.csv` from Kaggle.
2. Keep the CSV file and the notebook in the same folder.
3. Install libraries: `pip install pandas numpy matplotlib seaborn`
4. Open the notebook in Jupyter and click **Run All**.

✅ Conclusion: Problem and Solutions
Problem:** 54.7% of orders are delivered late, mostly by 1–2 days, and the delay is the same across all regions, segments and months.

**Solutions:**
1. Fix shipping modes first:** review First Class and Second Class carriers, or set realistic delivery promises for them.
2. Improve the process company-wide:** faster order processing and dispatch can turn most 1–2 day late orders into on-time ones.
3. Track late delivery % every month** as a KPI with a target, so improvement can be measured.
