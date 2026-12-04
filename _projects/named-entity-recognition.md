---
title: "Named-Entity Recognition with NLTK"
excerpt: "Classical NLP using POS tagging, named-entity chunking and entity frequency analysis."
collection: projects
category: Classical NLP
header:
  teaser: /assets/images/named-entity-recognition/named_entity_distribution.png
---

## Project Overview

Extraction and classification of named entities from a text
article using the pre-trained NLTK named-entity recognition model.

## Methodology

- Sentence and word tokenisation
- Part-of-speech (POS) tagging
- Binary named-entity recognition
- Named-entity classification
- Entity frequency analysis

## Key Results

A total of 101 named-entity occurrences were extracted.

| Entity Type | Frequency | Percentage |
|-------------|-----------|------------|
| ORGANIZATION | 49 | 48.5% |
| PERSON | 38 | 37.6% |
| GPE | 14 | 13.9% |

## Named-Entity Distribution

![Named-Entity Distribution](/assets/images/named-entity-recognition/named_entity_distribution.png)

## Limitations

Manual inspection identified several incorrect entity classifications.
Quantitative evaluation was not performed due to the absence of
ground-truth entity annotations.

## Technologies

Python, NLTK, Pandas, Matplotlib.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/Named-Entity-Recognition-with-NLTK)