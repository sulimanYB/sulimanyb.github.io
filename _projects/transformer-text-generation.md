---
title: "Transformer-Based Text Generation"
excerpt: "Comparative evaluation of Transformer-based text generation strategies using GPT-2, PyTorch and Hugging Face."
category: Generative AI and LLMs
collection: projects
header:
  teaser: /assets/images/transformer-text-generation/generation_evaluation.png
---

## Project Overview

This project investigates autoregressive text generation using a pretrained GPT-2 Transformer model. Six decoding strategies are evaluated to identify trade-offs between lexical diversity, repetition, perplexity and computational performance.

## Methodology

- Pretrained GPT-2 decoder-only Transformer with approximately 124 million parameters.
- Six decoding strategies: greedy decoding, beam search, temperature sampling, top-k sampling, top-p sampling and combined sampling.
- Ten input prompts spanning five text domains.
- Controlled experiments producing 60 text continuations.
- Quantitative evaluation using lexical diversity, bigram repetition rate, perplexity, generation latency and throughput.

## Results

![Text Generation Evaluation](/assets/images/transformer-text-generation/generation_evaluation.png)

### Key Findings

- Top-p sampling achieved the highest lexical diversity, with Distinct-1 and Distinct-2 scores of 0.7892 and 0.9793, respectively.
- Top-p sampling reduced bigram repetition by **95.5%** compared with greedy decoding.
- Beam search achieved the lowest perplexity (1.7904) but exhibited the highest bigram repetition rate (64.89%).
- Temperature sampling achieved the highest generation throughput at 128.84 tokens per second.

The results demonstrate a trade-off between lexical diversity and model-based predictability, highlighting the importance of selecting decoding strategies according to application-specific requirements.

## Technologies

Python, PyTorch, Hugging Face Transformers, NumPy, Pandas, Matplotlib, Jupyter Notebook and CUDA.

## GitHub Repository

[Transformer-Based Text Generation](https://github.com/sulimanYB/Transformer-Text-Generation)
