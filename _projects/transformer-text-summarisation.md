---
title: "Transformer-Based Text Summarisation and Evaluation"
excerpt: "Comparison of pretrained BART and T5 models for abstractive text summarisation using lexical and semantic evaluation metrics."
category: Transformers
collection: projects
header:
  teaser: /assets/images/transformer-text-summarisation/summarisation_evaluation.png
---

## Project Overview

This project compares two pretrained encoder–decoder Transformer models, BART and T5, for abstractive text summarisation using the CNN/DailyMail dataset.

## Methodology

- Random sampling of 100 articles from the test set.
- Text tokenisation and input truncation.
- Summary generation using beam search.
- Evaluation using ROUGE-1, ROUGE-2, ROUGE-L and BERTScore.
- Comparison of compression ratio and generation time.

## Results

| Metric | BART | T5 |
|---|---:|---:|
| ROUGE-1 | 0.4206 | 0.3979 |
| ROUGE-2 | 0.1947 | 0.1778 |
| ROUGE-L | 0.2924 | 0.2794 |
| BERTScore | 0.8775 | 0.8714 |
| Compression Ratio | 11.62% | 10.62% |
| Generation Time (s) | 1.0483 | 1.2774 |

![Summarisation Evaluation](/assets/images/transformer-text-summarisation/summarisation_evaluation.png)

BART achieved higher similarity scores and approximately 18% lower mean generation time, while T5 produced slightly shorter summaries.

## Technologies

Python, PyTorch, Hugging Face Transformers, Hugging Face Datasets, ROUGE, BERTScore, Pandas and Matplotlib.

## GitHub Repository

[View Project on GitHub](https://github.com/sulimanyb/Transformer-Text-Summarisation)