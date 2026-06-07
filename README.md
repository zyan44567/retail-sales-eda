# 🛒 Retail Sales EDA + Profit Prediction

Exploratory data analysis on a synthetic superstore dataset, ending with a Random Forest classifier that predicts whether an order will be profitable before it ships.

---

## 📌 Project Summary

Most businesses know their total revenue. Few know *which orders are silently killing their margins*. This project digs into 2,000 retail orders across 3 years to find exactly that — and then trains a model to flag risky orders automatically.

---

## 🔍 What's Covered

| Section | Description |
|---------|-------------|
| Data Generation | Synthetic superstore data — 2,000 orders, 2021–2023 |
| Data Quality Check | Nulls, dtypes, duplicates, descriptive stats |
| Category Analysis | Sales, profit, and margin by Furniture / Office Supplies / Technology |
| Discount Analysis | Scatter + bucket breakdown showing how deep discounts destroy profit |
| Time Series Trend | Monthly sales & profit dual-axis line chart |
| Regional Heatmap | Profit by Region × Category |
| Sub-Category Ranking | Horizontal bar chart of best and worst performers |
| Correlation Matrix | Relationships between sales, discount, quantity, profit |
| **ML — Random Forest** | Binary classification: profitable order vs loss-making order |

---

## 🤖 Machine Learning

- **Task:** Binary classification — predict if an order will be profitable
- **Model:** Random Forest Classifier (200 trees, max depth 8)
- **Features:** Category, sub-category, region, segment, ship mode, discount, quantity, month
- **Key finding:** Discount rate is the single strongest predictor of unprofitability — validating the EDA

---

## 📊 Key Insights

1. **Discounts above 30% consistently produce negative profit** — cap at 20%
2. **Technology has the highest profit margin** despite mid-range order volume
3. **Furniture drives revenue but thins margins** — review supplier or discount policy
4. **Q4 shows seasonal revenue spikes** — plan inventory accordingly
5. **Discount and profit margin are strongly negatively correlated (≈ –0.7)**

---

## 🛠️ Tech Stack

- Python 3.10
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (RandomForestClassifier)

---

## 🚀 Run It

```bash
git clone https://github.com/YOUR_USERNAME/retail-sales-eda
cd retail-sales-eda
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook eda_superstore_analysis.ipynb
```

No external dataset needed — data is generated inside the notebook.

---

## 📁 Files
