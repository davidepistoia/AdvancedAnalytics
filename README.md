# Advanced Analytics: Retail Sales & Apple Quality

End-to-end data analytics project covering exploratory analysis, regression, classification, clustering, and time series forecasting on real-world retail data. Built as the final project for the **Advanced Analytics course at start2impact University**.

## Overview

The project is split into three parts:

1. **Retail sales analysis & profitability regression** — exploring which cities, product categories, and customer profiles drive the most value, then building regression models (Linear and Polynomial Regression) to estimate the expected profitability (`Rating`) of a transaction.
2. **Apple quality classification** — a vertical deep-dive into a single product category, classifying apples as `good` or `bad` based on physical attributes (size, weight, sweetness, crunchiness, juiciness, ripeness, acidity), using Logistic Regression, Decision Trees, and K-Means clustering.
3. **Revenue time series forecasting** — analyzing how daily gross income evolves over time and comparing a simple linear trend against an XGBoost regressor to capture seasonality and short-term fluctuations.

## Datasets

| Dataset | Description | Rows |
|---|---|---|
| `supermarket_sales.csv` | Transaction-level retail sales data (branch, city, customer type, gender, product line, pricing, ratings) | 1,000 |
| `apple_quality.csv` | Physical/chemical attributes of apples labeled by quality | 4,000 |

## Methods & tools

- **Data manipulation & stats**: `numpy`, `pandas`, `scipy`
- **Preprocessing**: `StandardScaler`, `OneHotEncoder`, `ColumnTransformer`
- **Modeling**:
  - Regression: Linear Regression, Polynomial Regression
  - Classification: Logistic Regression, Decision Tree (`GridSearchCV` hyperparameter tuning)
  - Clustering: K-Means
  - Time series: Linear Regression vs. `XGBoost`
- **Evaluation**: RMSE, MAE, MSE, R², F1-score, confusion matrix, ROC/precision-recall curves
- **Visualization**: `matplotlib`, `seaborn`

## Key results

- Best apple quality classifier: optimized Decision Tree with **F1-score = 0.81** (81% accuracy); `Ripeness`, `Size`, and `Sweetness` were the most important predictive features.
- Revenue forecasting: XGBoost reduced the mean squared error from **~5,224** (linear trend baseline) to **~357**, capturing seasonal patterns the linear model missed.
- Profitability regression on the raw sales data highlighted the limits of predicting subjective ratings from transactional features alone — an instructive negative result discussed in the notebook.

## Project structure

```
.
├── DavidePistoia_AdvancedAnalytics.ipynb   # Main analysis notebook
├── data/
│   ├── supermarket_sales.csv
│   └── apple_quality.csv
└── README.md
```

## How to run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Install dependencies:
   ```bash
   pip install numpy pandas scipy scikit-learn matplotlib seaborn xgboost
   ```
3. Open `DavidePistoia_AdvancedAnalytics.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run the cells in order.

> Note: the notebook was originally developed on Google Colab and mounts Google Drive to load the CSV files. If running locally, update the file paths to point to the local `data/` folder instead.

## Author

Davide Pistoia — final project for the Advanced Analytics course, [start2impact University](https://www.start2impact.it/).

## License

This project is shared for educational and portfolio purposes.
