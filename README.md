# 🚚 Supply Chain Disruption & Demand Forecasting

> **Author:** Acharya Jeevan Janardhan  
> **Role Applied:** Data Analyst — Daxwell  
> **Tools:** Python · SQL (SQLite) · Power BI / Tableau · scikit-learn

---

## 📌 Project Overview

This project simulates a real-world supply chain analytics pipeline — answering the question:

> *"Can we predict product demand and flag supply chain risks before they hurt the business?"*

Using a rich supply chain dataset, I built an end-to-end pipeline covering data cleaning, SQL analysis, machine learning forecasting, and an interactive dashboard — designed to deliver **actionable business insights**, not just pretty charts.

---

## 🗂️ Project Structure

```
supply-chain-analysis/
│
├── data/
│   ├── supply_chain_data.csv          # Raw dataset (download from Kaggle)
│   ├── supply_chain_clean.csv         # Cleaned & feature-engineered data
│   └── supply_chain_predictions.csv   # Final data with ML predictions
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb         # Data cleaning & feature engineering
│   ├── 02_sql_analysis.ipynb          # SQL business queries
│   └── 03_demand_forecasting.ipynb    # ML forecasting + stockout risk model
│
│
└── README.md
```

---

## 📊 Phase Breakdown

### Phase 1 — Data Cleaning (`01_data_cleaning.ipynb`)
- Standardized column names, fixed data types
- Imputed missing values (median for numeric, mode for categorical)
- Removed duplicates
- **Feature engineering:**
  - `profit` and `profit_margin_pct`
  - `stockout_risk` flag (stock < 20% of average)
  - `supplier_reliability_score` (composite of defect rate + lead time)

### Phase 2 — SQL Analysis (`02_sql_analysis.ipynb`)
Loaded clean data into SQLite and ran 5 key business queries:

| Query | Insight |
|-------|---------|
| Revenue by product type | Which products drive profit? |
| Supplier risk matrix | Who are our riskiest suppliers? |
| Shipping route costs | Where are we overspending on logistics? |
| Stockout risk SKUs | Which products are about to run out? |
| Transportation mode efficiency | Air vs Road vs Sea — cost vs speed tradeoffs |

### Phase 3 — Demand Forecasting (`03_demand_forecasting.ipynb`)
- **Random Forest Regressor** to predict units sold
- **Random Forest Classifier** to predict stockout risk
- Cross-validated model performance (R² and MAE)
- Feature importance analysis — what drives demand most?
- Exported predictions to CSV for dashboard consumption

### Phase 4 — Dashboard (Power BI)
4 key pages:
1. **Executive Overview** — KPIs, total revenue, profit, units sold
2. **Supplier Risk** — Defect rates, lead times, reliability scores
3. **Demand Forecast** — Actual vs predicted, 30/60/90-day projections
4. **Stockout Alerts** — At-risk SKUs ranked by revenue impact

---

## 🔧 How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Steps
```bash
# 1. Download dataset from Kaggle
#    https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis
#    Place supply_chain_data.csv in the data/ folder

# 2. Run notebooks in order
jupyter notebook notebooks/01_data_cleaning.ipynb
jupyter notebook notebooks/02_sql_analysis.ipynb
jupyter notebook notebooks/03_demand_forecasting.ipynb

# 3. Open dashboard
#    Open dashboard/supply_chain_dashboard.pbix in Power BI Desktop
#    Refresh data source to point to data/supply_chain_predictions.csv
```

---

## 💡 Key Business Insights

- **Stockout risk** is concentrated in a handful of high-revenue SKUs — early intervention can protect significant revenue
- **Supplier reliability** varies dramatically; 2-3 suppliers account for the majority of defect-related costs
- **Air transport** is 3× more expensive than road but 40% faster — only justified for high-value, time-sensitive shipments
- **Demand is predictable** — the Random Forest model achieves R² > 0.85, enabling reliable forward planning

---

## 📦 Dataset

- **Source:** [Supply Chain Analysis — Kaggle](https://www.kaggle.com/datasets/harshsingh2209/supply-chain-analysis)
- **Features:** SKU, product type, supplier, shipping carrier, routes, lead time, defect rates, revenue, costs, stock levels, and more

---

## 📬 Contact

**Acharya Jeevan Janardhan**  
📧 your.email@example.com  
🔗 [LinkedIn](https://linkedin.com) | [GitHub](https://github.com)
