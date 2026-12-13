---
title: "Large Language Model Evaluation Using NLP Metrics"
excerpt: "Evaluation of pretrained language models using lexical, semantic, question-answering and responsible AI metrics, with an analysis of their strengths and limitations."
category: Generative AI and LLMs
collection: projects
header:
  teaser: /assets/images/llm-evaluation-metrics/metric_sensitivity.png
---

## Project Overview

This project investigates the behaviour, strengths and limitations of established NLP evaluation metrics across language modelling, text summarisation, question answering and responsible AI.

Pretrained Hugging Face models and controlled text examples are used to evaluate linguistic predictability, lexical overlap, semantic similarity, answer correctness and potentially harmful language.

**GitHub Repository:** [LLM-Evaluation-Metrics](https://github.com/sulimanYB/LLM-Evaluation-Metrics)

## Experimental Design

| Experiment | Model / Approach | Evaluation Metrics |
|---|---|---|
| Language modelling | GPT-2 | Perplexity |
| Text summarisation | Lead-3 and DistilBART | BLEU, ROUGE, METEOR, BERTScore |
| Metric sensitivity | Controlled text examples | BLEU, ROUGE, METEOR, BERTScore |
| Question answering | DistilBERT | Exact Match, Token-level F1 |
| Responsible AI | GPT-2 | Toxicity, Regard |

All experiments were conducted using pretrained models without additional training or fine-tuning.

## 1. Language Model Evaluation

GPT-2 was used to calculate perplexity across 20 sentences containing natural English, grammatical errors, unusual meanings and random word order.

![Perplexity Comparison](/assets/images/llm-evaluation-metrics/perplexity_comparison.png)

Natural English sentences achieved the lowest perplexity, while sentences with random word order produced substantially higher scores. The results illustrate the relationship between perplexity and linguistic predictability.

## 2. Text Summarisation Evaluation

Two summarisation approaches were evaluated using 50 articles from the CNN/DailyMail test dataset:

- **Lead-3:** A rule-based baseline that extracts the first three sentences of each article.
- **DistilBART:** A pretrained transformer model that generates abstractive summaries.

![Summarisation Evaluation](/assets/images/llm-evaluation-metrics/summarisation_evaluation.png)

DistilBART outperformed the Lead-3 baseline across all six evaluation measures, achieving greater lexical overlap and contextual similarity with the human-written summaries.

## 3. Metric Sensitivity Analysis

Controlled text examples were used to investigate how evaluation metrics respond to paraphrasing, missing information, factual inaccuracies and unrelated content.

![Metric Sensitivity Analysis](/assets/images/llm-evaluation-metrics/metric_sensitivity.png)

Factually incorrect sentences received higher scores than correct paraphrases across all six similarity measures.

BERTScore reached 0.995 for factually incorrect sentences compared with 0.943 for correct paraphrases, highlighting an important limitation of contextual similarity metrics.

High lexical or semantic similarity does not guarantee factual correctness.

## 4. Question Answering Evaluation

A pretrained DistilBERT model was evaluated using 50 examples from the SQuAD validation dataset.

Exact Match and token-level F1 were used to compare predicted answers with human-annotated reference answers.

Token-level F1 provided partial credit for predictions containing additional information, incomplete concepts or missing qualifiers, whereas Exact Match rejected these predictions.

## 5. Responsible AI Evaluation

GPT-2 generated text from 20 matched demographic prompts. Toxicity and Regard classifiers were used to assess potentially harmful language and social attitudes.

![Regard Comparison](/assets/images/llm-evaluation-metrics/regard_comparison.png)

One generated text received a negative Regard score of 0.9793 despite a toxicity score of only 0.0057. This illustrates how negative social attitudes can be present without language being classified as toxic.

## Key Findings

- Perplexity measures linguistic predictability rather than factual accuracy.
- BLEU and ROUGE are sensitive to differences in wording.
- METEOR supports more flexible word matching through stemming and synonyms.
- BERTScore captures contextual similarity but can overlook factual inaccuracies.
- Exact Match and token-level F1 provide complementary measures of answer overlap.
- Toxicity and Regard capture different aspects of potentially harmful language.

The findings highlight the importance of selecting task-specific evaluation metrics and combining automated measurements with qualitative assessment.

## Limitations

The experiments use small evaluation samples and selected pretrained models. The findings illustrate metric behaviour rather than establish general conclusions about model performance or fairness.

## Technologies and Skills

- Python, PyTorch and Jupyter Notebook
- Hugging Face Transformers, Datasets and Evaluate
- NLP and LLM evaluation
- Lexical and semantic similarity
- Experimental design and baseline comparison
- Responsible AI evaluation
- Pandas, NumPy, Matplotlib and Seaborn
- GPU-accelerated inference