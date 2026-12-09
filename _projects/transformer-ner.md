---
title: "Transformer-Based Named Entity Recognition"
excerpt: "Named entity recognition using pretrained BERT, with performance evaluation and error analysis on the CoNLL-2003 dataset."
category: Transformers
header:
  teaser: /assets/images/transformer-ner/entity_f1_scores.png
---

## Overview

This project evaluates a pretrained BERT model for Named Entity
Recognition (NER) on the CoNLL-2003 test dataset. The model identifies
people, organisations, locations and miscellaneous named entities.

No additional training or fine-tuning is performed.

## Dataset

The test dataset contains 3,453 sentences and 5,648 named entities.

![Entity Distribution](/assets/images/transformer-ner/entity_distribution.png)

## Methodology

- Pretrained BERT model (`dslim/bert-base-NER`)
- BIO tagging and subword tokenisation
- Word-level prediction alignment
- Entity-level evaluation using seqeval
- Error analysis

## Results

| Metric | Score |
|---|---:|
| Entity-level Precision | 90.66% |
| Entity-level Recall | 91.93% |
| Micro F1-score | 91.29% |
| Macro F1-score | 89.78% |
| Token-level Accuracy | 98.25% |

![F1-score by Entity](/assets/images/transformer-ner/entity_f1_scores.png)

## Key findings

The model performed best on people and locations, achieving
F1-scores of 95.73% and 93.07%, respectively. Miscellaneous
entities were more difficult to recognise, with an F1-score
of 80.42%.

Error analysis identified incorrect entity classifications,
false positives and errors in the original dataset annotations.

## Technologies

Python, PyTorch, Hugging Face Transformers, Hugging Face
Datasets, Seqeval, Pandas and Matplotlib.

## GitHub repository

[View project on GitHub](https://github.com/sulimanYB/Transformer-Based-Named-Entity-Recognition)