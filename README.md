# 🛒 Customer Spending Pattern Analysis & Category Prediction

> **B.Tech Data Science Portfolio Project** — End-to-end ML pipeline analyzing 5,313+ consumer transactions to uncover spending patterns and predict primary spending categories.

**Author:** Rishabh Saluja | B.Tech Data Science, Year 2  
**Tools:** Python · Pandas · Scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

---

## 📌 Resume Bullets

- Performed **EDA on 5,313+ transaction records** across 8 spending categories using Pandas & Seaborn
- Applied **K-Means clustering (K=2)** to segment 400 customers; achieved **silhouette score of 0.31**
- Built **Random Forest multi-class classifier**; achieved **92.50% accuracy, 0.92 weighted F1-score** (88.00% ± 2.92% mean CV accuracy across 5 folds)
- Produced **13+ data visualizations**: heatmaps, trend plots, confusion matrix, PCA scatter, feature importance
- Engineered **25+ customer-level features** from raw transactions (spend ratios, txn frequency, category wallet share) using Pandas
- Built **reproducible ML pipeline** in Jupyter Notebook: ingestion → cleaning → feature engineering → clustering → classification → evaluation
- Version-controlled on GitHub with clean, well-commented code

---

## 🗂️ Project Structure

```
customer-spending-analysis/
├── Customer_Spending_Analysis.ipynb   # Main notebook — all code, comments & visuals
├── transactions.csv                   # Dataset (auto-generated on first run)
├── plots/                             # 13 saved PNG visualizations
│   ├── 01_category_distribution.png
│   ├── 02_03_distribution_boxplot.png
│   ├── 04_monthly_trend.png
│   ├── 05_heatmap_category_payment.png
│   ├── 06_heatmap_hour_day.png
│   ├── 07_08_segment_payment.png
│   ├── 09_10_city_correlation.png
│   ├── 11_elbow_silhouette.png
│   ├── 12_13_cluster_pca_profile.png
│   ├── 14_confusion_matrix.png
│   ├── 15_16_importance_cv.png
│   ├── 17_stacked_monthly.png
│   └── 18_segment_category_heatmap.png
├── requirements.txt
└── README.md
```

---

## 🔁 Pipeline Overview

```
Raw Data (5,313 transactions)
  │
  ▼
Data Cleaning
  → Fill nulls (merchant, city)
  → Remove duplicates
  → IQR outlier removal on amount
  │
  ▼
Temporal Feature Extraction
  → hour, day_of_week, month, quarter, is_weekend
  │
  ▼
EDA — 13+ Visualizations
  → Distributions, heatmaps, trends, correlations, segment analysis
  │
  ▼
Customer-Level Aggregation (400 customers × 25 features)
  → Spend stats, category wallet share %, txn frequency, weekend ratio
  │
  ├──► K-Means Clustering
  │      → StandardScaler → K=2–9 sweep → Silhouette = 0.31
  │      → PCA 2D scatter + cluster profile heatmap
  │
  └──► Random Forest Classifier
         → Stratified 80/20 split
         → 92.50% accuracy | 0.92 F1 (weighted)
         → 5-fold CV: 88.00% ± 2.92%
         → Confusion matrix + feature importance
```

---

## 📊 Key Results

| Metric | Value |
|---|---|
| Dataset size | 5,313 transactions |
| Customers | 400 unique |
| Spending categories | 8 |
| K-Means K | 2 |
| Silhouette Score | 0.31 |
| RF Accuracy | **92.50%** |
| F1-Score (weighted) | **0.92** |
| CV Accuracy (5-fold) | 88.00% ± 2.92% |
| Visualizations | 13 PNG files (18 charts) |

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data manipulation | `pandas`, `numpy` |
| Visualization | `matplotlib`, `seaborn` |
| Machine Learning | `scikit-learn` |
| Clustering | `KMeans`, `silhouette_score`, `PCA` |
| Classification | `RandomForestClassifier`, `cross_val_score` |
| Environment | Jupyter Notebook, Python 3.13 |

---

## ⚡ Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/customer-spending-analysis.git
cd customer-spending-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch notebook
jupyter notebook Customer_Spending_Analysis.ipynb
```

> Run all cells top-to-bottom. The dataset (`transactions.csv`) is generated automatically in **Section 2** — no external download needed.

---

## 📈 Visualizations Included

| File | Charts Inside | Type |
|---|---|---|
| `01_category_distribution` | Transaction count by category | Horizontal bar |
| `02_03_distribution_boxplot` | Amount distribution + spend range by category | Histogram + Boxplot |
| `04_monthly_trend` | Monthly total spending trend | Line + fill |
| `05_heatmap_category_payment` | Avg spend: category × payment method | Heatmap |
| `06_heatmap_hour_day` | Transactions: hour × day of week | Heatmap |
| `07_08_segment_payment` | Avg spend by segment + payment method share | Bar + Pie |
| `09_10_city_correlation` | Top cities by spend + feature correlation | Bar + Heatmap |
| `11_elbow_silhouette` | Elbow curve + silhouette score vs K | Line plots |
| `12_13_cluster_pca_profile` | PCA cluster scatter + cluster profile | Scatter + Heatmap |
| `14_confusion_matrix` | Random Forest confusion matrix | Annotated heatmap |
| `15_16_importance_cv` | Feature importance + CV fold scores | Bar charts |
| `17_stacked_monthly` | Monthly spend by category | Stacked bar |
| `18_segment_category_heatmap` | Avg spend: segment × category | Heatmap |

---

## 🔮 Stretch Goals

- [ ] Hyperparameter tuning with `GridSearchCV`
- [ ] Model comparison: XGBoost vs SVM vs Logistic Regression
- [ ] SHAP values for model explainability
- [ ] Streamlit web dashboard deployment
- [ ] Swap in real dataset (Kaggle Credit Card Transactions)

---

## 📄 License

MIT — free to use, fork, and extend.
