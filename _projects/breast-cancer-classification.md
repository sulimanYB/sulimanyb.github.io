---
title: "Breast Cancer Classification"
excerpt: "Breast cancer classification using decision trees and ensemble methods."
category: "Machine Learning"
header:
  teaser: /assets/images/breast-cancer-classification/decision_boundaries.png
---

## Project Overview

A machine learning project to classify breast tumours as malignant or benign and investigate the impact of hyperparameter tuning and ensemble learning on classification performance.

## Dataset

- 569 observations.
- 30 numerical predictor features.
- 357 benign and 212 malignant cases.
- No missing values after data cleaning.

## Methodology

- Two-feature classification and decision boundary visualisation.
- Comparison of Gini impurity and entropy.
- Voting Classifier combining Logistic Regression, KNN and Decision Tree.
- Hyperparameter optimisation using GridSearchCV.
- Bagging and out-of-bag evaluation.
- AdaBoost using decision stumps.
- Feature importance and model interpretability.

## Decision Boundaries

![Decision Boundaries](/assets/images/breast-cancer-classification/decision_boundaries.png)

Comparison of linear and tree-based decision boundaries using two selected features.

## Results

| Model | Accuracy | F1-score | ROC-AUC |
|---|---:|---:|---:|
| Baseline Decision Tree | 0.930 | 0.905 | 0.925 |
| Tuned Decision Tree | 0.947 | 0.923 | 0.983 |
| Bagging | 0.947 | 0.923 | 0.984 |
| AdaBoost | 0.956 | 0.937 | 0.992 |

AdaBoost achieved the highest accuracy and ROC-AUC, while the baseline Decision Tree retained the highest recall for malignant cases.

## ROC Curve Comparison

![ROC Curves](/assets/images/breast-cancer-classification/ensemble_roc_curves.png)

## Confusion Matrices

![Confusion Matrices](/assets/images/breast-cancer-classification/ensemble_confusion_matrices.png)

The results highlight the trade-off between precision and recall and the importance of evaluating classification performance beyond accuracy alone.

The analysis is based on a single train/test split and is not intended for clinical diagnosis.

## Technologies

Python, Pandas, Scikit-learn, Matplotlib and Jupyter Notebook.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/Cancer_prediction_using_two_features_decision_trees)