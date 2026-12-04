---
title: "Fake News Classification"
excerpt: "Text classification using Bag-of-Words, TF-IDF and optimised Naive Bayes."
category: "Classical NLP"
header:
  teaser: /assets/images/fake-news-classification/confusion_matrices.png
---

## Project Overview

A classical NLP project comparing Bag-of-Words and TF-IDF feature representations for fake news classification using Multinomial Naive Bayes.

## Dataset

- 6,335 original news articles.
- 6,060 unique articles after duplicate removal.
- 4,060 training samples and 2,000 test samples.
- Approximately balanced classes.
- No missing values or conflicting labels for identical texts.

## Methodology

- Exploratory data analysis and duplicate removal.
- Stratified training and test split.
- Bag-of-Words and TF-IDF feature extraction.
- Sparse text representations.
- Multinomial Naive Bayes classification.
- Hyperparameter optimisation using GridSearchCV.
- Stratified five-fold cross-validation.
- Scikit-learn pipelines for data leakage prevention.
- Model interpretation using feature log-probabilities.

## Hyperparameter Optimisation

![Alpha Tuning](/assets/images/fake-news-classification/alpha_tuning.png)

## Results

| Model | Alpha | Test Accuracy | Macro F1 |
|---|---:|---:|---:|
| Bag-of-Words — Baseline | 1.00 | 88.60% | 0.8859 |
| Bag-of-Words — Tuned | 0.05 | 89.55% | 0.8955 |
| TF-IDF — Baseline | 1.00 | 82.90% | 0.8256 |
| TF-IDF — Tuned | 0.01 | **91.00%** | **0.9100** |

The optimised TF-IDF model achieved a cross-validation accuracy of 89.53% and improved test accuracy by 8.10 percentage points compared with its baseline.

## Confusion Matrix Comparison

![Confusion Matrices](/assets/images/fake-news-classification/confusion_matrices.png)

## Model Interpretation

The difference in learned feature log-probabilities was used to identify the most discriminative terms associated with each class.

![Discriminative Terms](/assets/images/fake-news-classification/discriminative_terms.png)

## Limitations

The classifier may learn source-specific vocabulary, topics and writing styles rather than factual accuracy. Generalisation to unfamiliar news sources has not been established.

## Technologies

Python, NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn and Jupyter Notebook.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/NLP_fake_news_classifier)
