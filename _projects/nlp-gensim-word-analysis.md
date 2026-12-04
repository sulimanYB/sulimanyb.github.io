---
title: "Word Frequency and TF-IDF Analysis with Gensim"
excerpt: "Classical NLP using NLTK and Gensim for word frequency analysis, document representation and TF-IDF keyword extraction."
header:
  teaser: /assets/images/nlp-gensim/top_tfidf_fifth_document.png
category: Classical NLP
---

## Project Overview

This project explores classical Natural Language Processing (NLP)
techniques to identify frequent and distinctive words across a
collection of Wikipedia articles using NLTK and Gensim.

## Dataset

- 12 Wikipedia articles
- 6,221 unique preprocessed words
- Computing and software engineering domain

## Methodology

- Text preprocessing using NLTK
- Gensim dictionary and corpus creation
- Bag-of-Words representation
- Document-level and corpus-level word frequency analysis
- TF-IDF weighting and keyword extraction

## Results

### Most Common Words in an Individual Document

![Document word frequencies](/assets/images/nlp-gensim/top_words_fifth_document.png)

### Most Common Words Across All Documents

![Corpus word frequencies](/assets/images/nlp-gensim/top_words_all_documents.png)

### Most Important Words Using TF-IDF

![TF-IDF word importance](/assets/images/nlp-gensim/top_tfidf_fifth_document.png)

## Key Findings

- Bag-of-Words identifies frequently occurring terms.
- TF-IDF highlights distinctive document-specific terms.
- TF-IDF helps identify keywords associated with topics such
  as exception handling, malware and reverse engineering.
- Neither representation captures semantic meaning or word order.

## Technologies

Python, NLTK, Gensim, Pandas, Matplotlib, Seaborn.

## GitHub Repository

[View source code on GitHub](https://github.com/sulimanYB/NLP-Gensim-Most-Common-and-Important-Words)