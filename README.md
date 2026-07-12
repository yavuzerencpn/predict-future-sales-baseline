# Predict Future Sales Baseline

This project is a baseline attempt for the Kaggle **Predict Future Sales** competition.

The dataset is more difficult than a standard regression dataset because the target is monthly sales, and the model needs to understand product, shop, and time-based behavior. I kept this project in my portfolio as a learning baseline, not as a final high-score solution.

## Project Goal

The goal was to predict monthly item sales by preparing the raw sales data and building a first regression model.

For this first version, I focused on:

- understanding the sales table,
- creating monthly item-shop level data,
- preparing a simple model-ready dataset,
- training baseline regression models,
- reviewing why the result was limited.

## Why This Project Was Difficult

This dataset needs more than a basic model. Sales depend on many time-based patterns such as:

- previous month sales,
- seasonal changes,
- shop behavior,
- item popularity,
- product category trends,
- lag features.

In this notebook, I did not build a full competition-level feature engineering pipeline. Because of that, the model result stayed limited.

## Result

The baseline model reached approximately:

| Metric | Result |
|---|---:|
| R2 Score | 0.20 |
| RMSE | 1.26 |

The score is not strong, but it helped me understand why time-series sales forecasting requires better feature engineering than simple regression projects.

## What I Learned

This project taught me that sales forecasting is not only about choosing a model. The most important part is preparing time-based features correctly. A stronger version of this project would need lag features, rolling averages, category-level trends, and a better train-test split based on time.

## Files

- `predict-future-sales-baseline.ipynb` - project notebook
- `README.md` - project summary
- `requirements.txt` - required Python libraries

## Tools

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Possible Improvements

- Add monthly lag features.
- Add rolling mean sales features.
- Use item category information.
- Use time-based validation instead of a random split.
- Try stronger models after feature engineering.
