---
title: "Water Potability Prediction with PyTorch"
excerpt: "Binary classification using neural networks, with a comparison of batch normalisation, dropout and weight decay."
category: Deep Learning
header:
  teaser: /assets/images/water-potability/model_comparison.png
---

## Overview

This project investigates water potability classification using
fully connected neural networks implemented in PyTorch.

Four model configurations were compared to assess the effects
of batch normalisation, dropout and weight decay.

## Methodology

- Exploratory data analysis
- Stratified data splitting
- Median imputation and feature standardisation
- Neural network training with early stopping
- Model comparison and classification threshold analysis

## Results

The baseline neural network achieved the best validation
Macro F1 and was selected for final test evaluation.

| Metric | Test result |
|---|---:|
| Accuracy | 68.90% |
| Macro F1 | 0.64 |
| ROC-AUC | 0.6943 |

![Model Comparison](/assets/images/water-potability/model_comparison.png)

![Validation Loss](/assets/images/water-potability/validation_loss_comparison.png)

The model demonstrated moderate predictive performance but is
not suitable for practical drinking-water safety decisions.

## Technologies

Python, PyTorch, pandas, NumPy, scikit-learn, Matplotlib, Seaborn.

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/Water-Potability-PyTorch)