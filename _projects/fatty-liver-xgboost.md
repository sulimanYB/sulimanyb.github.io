---
title: "Fatty Liver Disease Prediction Using XGBoost"
excerpt: "Classification of hepatic steatosis using NHANES clinical data, XGBoost and SHAP."
category: Classical Machine Learning
header:
  teaser: /assets/images/fatty-liver-xgboost/hyperparameter_surface.png
---

## Overview

This project uses XGBoost to identify hepatic steatosis from
demographic information, body measurements and routine blood tests.

The dataset contains 7,767 participants and 15 predictors
from the NHANES 2017–March 2020 survey.

## Methodology

- Data preparation and exploratory analysis
- Stratified train/validation/test split
- XGBoost classification
- Hyperparameter tuning and 3D performance visualisation
- Feature importance and SHAP analysis

## Hyperparameter Tuning

![Hyperparameter tuning](/assets/images/fatty-liver-xgboost/hyperparameter_surface.png)

## Results

| Metric | Score |
|---|---:|
| Accuracy | 79.07% |
| Precision | 80.06% |
| Recall | 84.38% |
| F1-score | 0.8216 |
| ROC-AUC | 0.8582 |

Waist circumference was the most influential predictor,
followed by triglycerides and BMI in the SHAP analysis.

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/Fatty-Liver-Disease-Prediction-XGBoost)