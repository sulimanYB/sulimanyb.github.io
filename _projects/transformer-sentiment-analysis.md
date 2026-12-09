---
title: "Transformer-Based Sentiment Analysis"
excerpt: "Comparative evaluation of DistilBERT and Logistic Regression on Amazon Reviews."
category: Transformers
header:
  teaser: /assets/images/transformer-sentiment/model_comparison.png
---

## Overview

This project compares an off-the-shelf DistilBERT sentiment
classifier with an existing TF-IDF and Logistic Regression
pipeline using 2,000 held-out Amazon reviews.

No additional Transformer fine-tuning is performed.

## Methodology

- Reuse of the existing classical NLP classification pipeline
- Pretrained DistilBERT model fine-tuned on SST-2
- Tokenisation and GPU-based batch inference
- Classification performance comparison
- Inference speed and throughput comparison
- Qualitative error analysis

## Results

| Metric | Logistic Regression | DistilBERT |
|---|---:|---:|
| Accuracy | 85.80% | 89.40% |
| Macro precision | 0.8580 | 0.8951 |
| Macro recall | 0.8579 | 0.8935 |
| Macro F1 | 0.8579 | 0.8938 |
| Inference time | 0.098 s | 7.237 s |

![Model Comparison](/assets/images/transformer-sentiment/model_comparison.png)

![Confusion Matrices](/assets/images/transformer-sentiment/confusion_matrices.png)

DistilBERT improves accuracy by 3.6 percentage points
and reduces classification errors by 25.4%.

Logistic Regression remains considerably faster,
highlighting the trade-off between classification
performance and computational efficiency.

The classifiers were trained on different datasets,
and inference times were measured on different hardware.

## Technologies

Python, PyTorch, Hugging Face Transformers, scikit-learn,
pandas, Matplotlib.

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/Transformer-Based-Sentiment-Analysis)