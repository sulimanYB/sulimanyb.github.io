---
title: "Amazon Reviews Sentiment Analysis"
excerpt: "Sentiment classification using TF-IDF, review length features and optimised logistic regression."
category: "Classical NLP"
header:
  teaser: /assets/images/amazon-sentiment-analysis/positive_wordcloud.png
---

## Project Overview

A classical NLP project using TF-IDF and logistic regression to classify Amazon customer reviews as positive or negative.

## Dataset

- 10,000 Amazon customer reviews.
- 8,000 training samples and 2,000 test samples.
- Approximately balanced sentiment classes.

## Exploratory Data Analysis

![Sentiment Distribution](/assets/images/amazon-sentiment-analysis/sentiment_distribution.png)

![Positive Reviews Word Cloud](/assets/images/amazon-sentiment-analysis/positive_wordcloud.png)

![Review Length Distribution](/assets/images/amazon-sentiment-analysis/review_length_distribution.png)

## Methodology

- Data quality checks for missing values, duplicate reviews and conflicting labels.
- Review length feature engineering.
- Stratified 80/20 train-test split.
- TF-IDF feature extraction using unigrams and bigrams.
- Custom stop-word removal while preserving negations.
- Feature transformation using ColumnTransformer.
- Logistic regression with hyperparameter tuning and five-fold cross-validation.
- Scikit-learn pipeline to prevent preprocessing leakage.

## Results

| Metric | Score |
|---|---:|
| Best regularisation parameter (C) | 1 |
| Cross-validation accuracy | 86.85% |
| Test accuracy | 85.80% |
| Macro precision | 0.8580 |
| Macro recall | 0.8579 |
| Macro F1-score | 0.8579 |
| ROC-AUC | 0.9296 |

The model achieved similar performance across both sentiment classes.
The small difference between cross-validation and test accuracy
suggests good generalisation.

## Confusion Matrix

![Confusion Matrix](/assets/images/amazon-sentiment-analysis/confusion_matrix.png)

## ROC Curve

![ROC Curve](/assets/images/amazon-sentiment-analysis/roc_curve.png)

## Limitations

TF-IDF does not fully capture semantic context, sarcasm or complex expressions of sentiment. Generalisation to reviews from other platforms has not been evaluated.

## Technologies

Python, NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn, WordCloud and Jupyter Notebook.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/Amazon-Reviews-Sentiment-Analysis)