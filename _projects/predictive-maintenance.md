---
title: "Intelligent Predictive Maintenance"
excerpt: "An end-to-end AI solution integrating machine learning, RAG and Generative AI for industrial predictive maintenance using Jiva.ai."
category: Generative AI and LLMs
header:
  teaser: /assets/images/predictive-maintenance/architecture.png
---

## Overview

This project explores how machine learning, Retrieval-Augmented Generation (RAG) and Generative AI can be combined to support industrial predictive maintenance.

A machine learning model predicts equipment failure from operating measurements. The prediction and sensor data guide the retrieval of relevant engineering knowledge, which a large language model uses to generate a contextual maintenance assessment.

The solution was developed using Jiva.ai, a no-code AI platform, integrating model training, hyperparameter tuning, model serving, knowledge retrieval and automated report generation.

## System Architecture

![System architecture](/assets/images/predictive-maintenance/architecture.png)

The solution consists of three interconnected workflows:

- **Model training and selection:** Train, tune and compare machine learning classifiers.
- **Knowledge base indexing:** Extract and index technical maintenance documentation.
- **AI inference and reporting:** Combine machine failure predictions with retrieved engineering knowledge to generate maintenance assessments.

## Dataset

The project uses the [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset) from the UCI Machine Learning Repository.

The dataset contains 10,000 synthetic machine observations with six predictive features.

| Feature | Description |
|---|---|
| Product type | Low, medium or high product quality category |
| Air temperature | Ambient temperature (K) |
| Process temperature | Process temperature (K) |
| Rotational speed | Rotational speed (rpm) |
| Torque | Applied torque (Nm) |
| Tool wear | Accumulated tool wear (min) |

The target variable indicates whether machine failure occurred.

Only 339 observations (3.39%) represent machine failures. Given this class imbalance, accuracy alone is insufficient for assessing model performance.

Identifiers and failure-type indicators were excluded from the predictive features to avoid inappropriate dependencies and target leakage.

## Machine Learning Development

The dataset was divided into training and validation sets using an 80:20 stratified split. The categorical product type was transformed using one-hot encoding.

Four classification algorithms were evaluated:

- Random Forest
- XGBoost
- Logistic Regression
- Gaussian Naive Bayes

Hyperparameter tuning was performed using Bayesian search with 20 iterations and five-fold cross-validation on the training data, using F1 as the scoring metric.

![Model training workflow](/assets/images/predictive-maintenance/training_workflow.png)

### Cross-Validation Results

![Cross-validation results](/assets/images/predictive-maintenance/cross_validation.png)

Random Forest achieved the highest mean cross-validation F1 score, followed by XGBoost.

### Validation Results

| Model | Accuracy | Failure Precision | Failure Recall | Failure F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.984 | 0.833 | 0.662 | 0.738 | 0.950 |
| XGBoost | 0.982 | 0.770 | 0.691 | 0.729 | 0.976 |
| Logistic Regression | 0.973 | — | — | — | 0.874 |
| Gaussian Naive Bayes | 0.958 | 0.353 | 0.265 | 0.303 | 0.837 |

![Failure-class model comparison](/assets/images/predictive-maintenance/failure_class_comparison.png)

The tuned Random Forest was selected for the inference workflow based on its F1 performance. XGBoost achieved a higher ROC-AUC and failure recall, highlighting the trade-off between detecting more failures and reducing false alarms.

Compared with the initial Random Forest baseline, the tuned model improved failure recall from 54.4% to 66.2% and failure-class F1 from approximately 0.67 to 0.738.

Class-specific validation metrics for Logistic Regression were not recovered from the archived results.

## Knowledge Base and RAG

A technical knowledge base was developed using engineering documentation from [Sandvik Coromant — Drilling Wear and Troubleshooting](https://www.sandvik.coromant.com/en-gb/knowledge/drilling/drilling-wear-and-troubleshooting).

The documentation covers tool wear, machining instability, cutting conditions, coolant delivery and troubleshooting procedures.

The knowledge base workflow involved OCR-based document extraction, vector indexing and semantic similarity search.

A text-splitting stage was subsequently introduced to improve retrieval granularity, although its effect on retrieval quality was not formally evaluated.

During inference, machine operating measurements and the predicted failure probability were used to construct a dynamic retrieval query. The top five search results were incorporated into the prompt supplied to the language model.

## Generative AI and Workflow Orchestration

![Inference workflow](/assets/images/predictive-maintenance/inference_workflow.png)

The inference workflow reuses the trained one-hot encoder and selected Random Forest model.

For each machine observation, the workflow:

1. Accepts six machine operating inputs.
2. Applies the saved preprocessing model.
3. Generates a machine failure prediction and estimated probability.
4. Constructs a retrieval query from the operating measurements and prediction.
5. Retrieves relevant technical maintenance guidance.
6. Combines the retrieved evidence and model outputs into a structured prompt.
7. Generates a maintenance assessment using Perplexity through Jiva.ai.

The prompt was designed to distinguish machine learning predictions from confirmed physical faults and discourage unsupported technical recommendations.

The generated report includes operating conditions, predicted failure risk, technical assessment, recommended inspections and supporting references.

## Application Demonstration

The final application provides a six-field input interface and automatically generates a maintenance report.

![Predictive maintenance application](/assets/images/predictive-maintenance/application_demo.png)

Two observations from the original dataset were used to demonstrate the workflow.

| Operating Measurement | No-Failure Example | Failure Example |
|---|---:|---:|
| Product type | M | L |
| Air temperature (K) | 298.1 | 298.9 |
| Process temperature (K) | 308.6 | 309.1 |
| Rotational speed (rpm) | 1551 | 2861 |
| Torque (Nm) | 42.8 | 4.6 |
| Tool wear (min) | 0 | 143 |
| Estimated failure probability | 0% | 98.8% |
| Illustrative risk classification | Low | High |

The low-risk example was generated using the earlier Random Forest serving model, while the 98.8% result was produced by the final tuned model.

For the low-risk observation, the generated assessment focused on routine monitoring and preventive maintenance. For the high-risk observation, it recommended further inspection of tool condition, machining stability, coolant delivery and operating parameters.

These examples demonstrate application functionality rather than independent model generalisation.

## Limitations and Future Improvements

The project was developed as a proof of concept rather than a production maintenance system.

- The dataset is synthetic and does not represent measurements from a specific operational machine.
- Model evaluation used a validation set for model selection, without a separate final test set.
- Failure probabilities were not calibrated, and risk thresholds were illustrative.
- The classifier predicts overall machine failure rather than diagnosing its underlying cause.
- The knowledge base contains general engineering guidance rather than machine-specific documentation.
- Retrieval relevance and generated report quality were not formally evaluated.
- The language model could introduce supplementary references beyond the indexed document.

Future work could investigate probability calibration, cost-sensitive classification, threshold optimisation, failure-type prediction and systematic RAG evaluation.

## Technologies and Skills

- Jiva.ai
- Machine learning and binary classification
- Bayesian hyperparameter optimisation
- Cross-validation and model evaluation
- Model serving
- OCR and document processing
- Vector search and RAG
- Prompt engineering
- Generative AI and Perplexity
- AI workflow orchestration

## Implementation Note

This project was originally developed in October 2026 using the Jiva.ai no-code platform.

My contribution involved designing, configuring, integrating, testing and evaluating the workflows using the platform's existing components rather than implementing the underlying algorithms from scratch.

The original platform is no longer accessible. This case study therefore presents archived implementation screenshots, recorded experimental results and reconstructed performance visualisations rather than a live application or reproducible source code.
