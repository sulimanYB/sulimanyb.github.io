---
title: "CNN-Based Sentiment Analysis with PyTorch"
excerpt: "Amazon reviews sentiment classification using trainable word embeddings and a 1D CNN."
category: Deep Learning
header:
  teaser: /assets/images/cnn-sentiment/learning_curves.png
---

## Overview

This project investigates binary sentiment classification
using trainable word embeddings and a convolutional neural
network implemented in PyTorch.

The dataset contains 10,000 Amazon customer reviews.

## Methodology

- Stratified training, validation and test splitting
- Word-level tokenisation and vocabulary construction
- Text encoding and padding
- Trainable word embeddings
- 1D convolution and global max pooling
- GPU-accelerated training with early stopping
- Classification evaluation and error analysis

## Results

The model with the lowest validation loss was selected
for test evaluation.

| Metric | Test result |
|---|---:|
| Accuracy | 83.15% |
| Macro precision | 0.8318 |
| Macro recall | 0.8312 |
| Macro F1 | 0.8313 |

![Learning Curves](/assets/images/cnn-sentiment/learning_curves.png)

![Confusion Matrix](/assets/images/cnn-sentiment/confusion_matrix.png)

Early stopping reduced overfitting by retaining the model
with the lowest validation loss.

Error analysis identified challenges with mixed sentiment,
broader textual context and potential dataset label noise.

The trained model and preprocessing components were saved
and verified for inference without retraining.

## Technologies

Python, PyTorch, CUDA, NumPy, pandas, scikit-learn, Matplotlib.

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/CNN-Based-Sentiment-Analysis-PyTorch)