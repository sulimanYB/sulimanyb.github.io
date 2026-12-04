---
title: "Bike Sharing Demand Prediction"
excerpt: "Predicting bike rental demand using tree-based ensemble regression models."
category: "Machine Learning"
header:
  teaser: /assets/images/bike-sharing/rf_feature_importance.png
---

## Project Overview

A machine learning project to predict hourly bike rental demand in the Capital Bikeshare programme in Washington, D.C., using weather and temporal features.

## Dataset

- 1,488 hourly observations.
- 11 predictor features.
- Target variable: total bike rentals.
- No missing values or duplicate records.
- 80:20 training and testing split.

## Methodology

- Exploratory data analysis.
- Feature selection and data preparation.
- Random Forest regression.
- Hyperparameter optimisation using GridSearchCV with 3-fold cross-validation.
- Gradient Boosting regression.
- Stochastic Gradient Boosting regression.
- Model evaluation and feature importance analysis.

## Results

| Model | RMSE | MAE | R² |
|---|---:|---:|---:|
| Random Forest (Tuned) | 51.739 | 34.013 | 0.945 |
| Stochastic Gradient Boosting | 51.969 | 35.101 | 0.945 |
| Gradient Boosting | 54.676 | 36.555 | 0.939 |

The tuned Random Forest achieved the lowest RMSE and MAE, explaining approximately 94.5% of the variance in test-set rental demand.

## Random Forest Feature Importance

![Random Forest Feature Importance](/assets/images/bike-sharing/rf_feature_importance.png)

## Gradient Boosting Feature Importance

![Gradient Boosting Feature Importance](/assets/images/bike-sharing/gb_feature_importance.png)

## Stochastic Gradient Boosting Feature Importance

![Stochastic Gradient Boosting Feature Importance](/assets/images/bike-sharing/sgbr_feature_importance.png)

## Key Findings

- Hourly rental demand exhibits clear commuting patterns.
- Rental patterns differ between working and non-working days.
- Stochastic Gradient Boosting outperformed standard Gradient Boosting.
- The tuned Random Forest achieved the best predictive performance on the test set.

The analysis is limited to two months of observations and a random train-test split rather than chronological forecasting. Only Random Forest underwent systematic hyperparameter tuning.

## Technologies

Python, NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn and Jupyter Notebook.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/Bike_sharing)