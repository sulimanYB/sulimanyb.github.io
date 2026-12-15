---
title: "Machine Learning Model Deployment with FastAPI"
excerpt: "Local deployment of a trained XGBoost model through a REST API using FastAPI, with input validation, authentication, logging and automated testing."
category: Model Deployment and MLOps
collection: projects
header:
  teaser: /assets/images/machine-learning-model-deployment-fastapi/deployment_architecture.png
---

## Project Overview

This project demonstrates the local deployment of a trained XGBoost classification model through a REST API using FastAPI. The model predicts hepatic steatosis using 15 demographic, anthropometric and laboratory predictors derived from the NHANES dataset.

The focus is on transforming a trained machine learning model into an accessible API service, separating model training from inference and client-side interaction.

## System Architecture

![Model deployment architecture](/assets/images/machine-learning-model-deployment-fastapi/deployment_architecture.png)

The model is trained offline, serialised in JSON format and loaded during FastAPI application startup. A Python client submits predictor values through an HTTP request and receives the predicted class and estimated probability in JSON format.

## Model Performance

The model was reproduced using the previously optimised XGBoost hyperparameters.

| Metric | Value |
|---|---:|
| Dataset size | 7,767 |
| Training samples | 6,601 |
| Test samples | 1,166 |
| Number of predictors | 15 |
| Test accuracy | 79.07% |
| Test ROC-AUC | 0.8582 |

## API Implementation

The application incorporates:

- Model loading through the FastAPI application lifespan.
- Pydantic request and response schemas.
- Numerical input validation.
- REST API prediction and health-check endpoints.
- API key authentication using environment variables.
- Application logging and inference error handling.
- Interactive API documentation through Swagger UI.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check application and model availability. |
| POST | `/predict` | Return the predicted class and estimated probability. |

## Automated Testing

Seven automated tests were implemented using pytest and FastAPI's TestClient.

| Test | Result |
|---|---|
| Health check | Passed |
| Valid prediction request | Passed |
| Missing predictor | Passed |
| Invalid predictor value | Passed |
| Missing API key | Passed |
| Invalid API key | Passed |
| Direct and API prediction consistency | Passed |

All seven tests passed without warnings. The consistency test confirmed that serving the model through the API preserved its predictions for the tested input.

## Technologies

Python, XGBoost, FastAPI, Pydantic, Uvicorn, Requests, python-dotenv, Pandas, NumPy, scikit-learn and pytest.

## Source Code

[View the project on GitHub](https://github.com/sulimanyb/Machine-Learning-Model-Deployment-FastAPI)