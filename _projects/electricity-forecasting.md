---
title: "Electricity Consumption Forecasting with PyTorch"
excerpt: "Short-term electricity consumption forecasting using RNN, LSTM, GRU and a persistence baseline."
category: "Deep Learning"
header:
  teaser: /assets/images/electricity-forecasting/forecast_comparison.png
---

## Project Overview

A time-series forecasting project comparing RNN, LSTM and GRU models using PyTorch. The models use the previous 24 hours of electricity consumption to predict the next 15-minute reading.

## Dataset

- 140,255 electricity consumption observations.
- Readings recorded at 15-minute intervals between 2011 and 2014.
- 70,175 training, 35,040 validation and 35,040 test observations.

## Exploratory Data Analysis

![Electricity Consumption Pattern](/assets/images/electricity-forecasting/consumption_pattern.png)

## Methodology

- Chronological training, validation and test split.
- Sliding windows of 96 observations.
- PyTorch tensors and DataLoaders.
- RNN, LSTM and GRU architectures.
- Adam optimiser and MSE loss.
- Training and validation loss monitoring.
- Comparison against a persistence baseline.

## Training and Validation Loss

![Training and Validation Loss](/assets/images/electricity-forecasting/training_validation_loss.png)

## Results

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | **0.0935** | **0.1998** |
| RNN | 0.1311 | 0.2102 |
| LSTM | 0.1220 | 0.2150 |
| GRU | 0.1342 | 0.2297 |

The persistence baseline outperformed all three neural networks. Among the neural networks, LSTM achieved the lowest MAE, while RNN achieved the lowest RMSE.

## Forecast Comparison

![Electricity Consumption Forecast Comparison](/assets/images/electricity-forecasting/forecast_comparison.png)

## Limitations

The original standardisation procedure could not be verified. Evaluation metrics are therefore reported on the supplied consumption scale. Only one-step-ahead forecasting was evaluated.

## Technologies

Python, PyTorch, NumPy, Pandas, Scikit-learn, Matplotlib and Jupyter Notebook.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/Electricity-Forecasting-PyTorch)