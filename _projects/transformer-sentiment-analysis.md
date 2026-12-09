---
title: "Transformer-Based Sentiment Analysis"
excerpt: "Comparative evaluation of Logistic Regression, CNN and DistilBERT on Amazon Reviews."
category: Transformers
header:
  teaser: /assets/images/transformer-sentiment/model_comparison.png
---

## Overview

This project compares three approaches to sentiment classification:

- Classical NLP: TF-IDF and Logistic Regression
- Deep Learning: Word embeddings and CNN
- Transformers: Pretrained DistilBERT

The Logistic Regression and CNN models were developed in
separate projects and are reused without retraining.

All three models are evaluated on the same 2,000 held-out
Amazon reviews.

## Methodology

- Reuse of the trained Logistic Regression and CNN models
- Pretrained DistilBERT fine-tuned on SST-2
- Text preprocessing and batch inference
- Classification performance comparison
- Inference speed and throughput comparison
- Qualitative error analysis

## Results

| Metric | Logistic Regression | CNN | DistilBERT |
|---|---:|---:|---:|
| Accuracy | 85.80% | 83.15% | 89.40% |
| Macro precision | 0.8580 | 0.8318 | 0.8951 |
| Macro recall | 0.8579 | 0.8312 | 0.8935 |
| Macro F1 | 0.8579 | 0.8313 | 0.8938 |
| Inference time | 0.104 s | 0.263 s | 7.267 s |

![Model Comparison](/assets/images/transformer-sentiment/model_comparison.png?v=2)

![Confusion Matrices](/assets/images/transformer-sentiment/confusion_matrices.png)

DistilBERT achieves the highest classification accuracy,
while Logistic Regression provides the fastest inference
and outperforms the CNN.

The relatively small training dataset may have limited
the CNN's ability to learn effective word embeddings
and sentiment patterns from scratch.

DistilBERT generalises well to Amazon Reviews despite
being fine-tuned on movie reviews.

The models have different training backgrounds, and inference
times are based on single-run measurements using different
hardware.

## Technologies

Python, PyTorch, Hugging Face Transformers, scikit-learn,
pandas, Matplotlib.

## Related Projects

- [Amazon Reviews Sentiment Analysis](https://github.com/sulimanYB/Amazon-Reviews-Sentiment-Analysis)
- [CNN-Based Sentiment Analysis with PyTorch](https://github.com/sulimanYB/CNN-Based-Sentiment-Analysis-PyTorch)

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/Transformer-Based-Sentiment-Analysis)