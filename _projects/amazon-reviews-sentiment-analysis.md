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

- Stratified 80/20 train-test split.
- TF-IDF feature extraction using unigrams and bigrams.
- Custom stop-word removal while preserving negations.
- Review length feature engineering.
- Feature transformation using ColumnTransformer.
- Logistic regression classification.
- Hyperparameter optimisation using GridSearchCV.
- Five-fold cross-validation.
- Scikit-learn pipeline to prevent feature extraction leakage.

## Results

| Metric | Score |
|---|---:|
| Cross-validation accuracy | 86.85% |
| Test accuracy | 85.80% |
| Macro precision | 0.8580 |
| Macro recall | 0.8579 |
| Macro F1-score | 0.8579 |
| ROC-AUC | 0.9296 |

The model achieved similar classification performance across both sentiment classes.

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