---
title: "Cloud Image Classification with PyTorch"
excerpt: "Multiclass image classification using a custom CNN with data augmentation and early stopping."
category: Deep Learning
header:
  teaser: /assets/images/cloud-classification/sample_images.png
---

## Overview

This project investigates cloud image classification using
a convolutional neural network implemented in PyTorch.

The dataset contains 960 images across seven cloud categories.

## Methodology

- Exploratory data analysis and image visualisation
- Stratified data splitting
- Image preprocessing and data augmentation
- Custom CNN with two convolutional blocks
- Model training with early stopping
- Multiclass classification evaluation

![Sample Images](/assets/images/cloud-classification/sample_images.png)

## Results

The model with the lowest validation loss was selected
for test evaluation.

| Metric | Test result |
|---|---:|
| Accuracy | 60.91% |
| Macro F1 | 0.6491 |
| Macro recall | 0.6770 |

![Learning Curves](/assets/images/cloud-classification/learning_curves.png)

![Confusion Matrix](/assets/images/cloud-classification/confusion_matrix.png)

Clear sky and stratiform clouds were classified well,
while visually similar cloud categories proved more
challenging.

The small dataset and class imbalance limit model performance.
The test set was also examined during earlier experiments.

## Technologies

Python, PyTorch, TorchVision, pandas, scikit-learn, Matplotlib.

## GitHub Repository

[View project on GitHub](https://github.com/sulimanYB/Cloud-Classification-PyTorch)