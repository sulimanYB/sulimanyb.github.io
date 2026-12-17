---
title: "Car Manual RAG Assistant"
excerpt: "An end-to-end Retrieval-Augmented Generation application using semantic retrieval, vector embeddings and large language models to generate context-grounded answers with source citations."
category: Generative AI and LLMs
collection: projects
header:
  teaser: /assets/images/car-manual-rag-assistant/application_screenshot.png
---

## Project Overview

This project demonstrates an end-to-end Retrieval-Augmented Generation (RAG) application that answers questions using a vehicle owner's manual.

The system combines PDF document processing, semantic embeddings, vector similarity search and large language models to generate context-grounded answers with PDF page citations.

A Streamlit interface enables users to interact with the application through natural language questions.

**GitHub Repository:** [Car-Manual-RAG-Assistant](https://github.com/sulimanYB/Car-Manual-RAG-Assistant)

## 1. Document Indexing Pipeline

The indexing pipeline converts the vehicle owner's manual into searchable vector representations stored in a persistent Chroma vector database.

![Document Indexing Pipeline](/assets/images/car-manual-rag-assistant/indexing_architecture.png)

The document processing stages include:

- PDF text extraction using PyMuPDF.
- Text preprocessing and removal of extraction artefacts.
- Overlapping document chunking.
- Semantic embedding generation.
- Persistent vector storage with source metadata.

| Property | Value |
|---|---:|
| PDF pages | 640 |
| Document chunks | 1,364 |
| Maximum chunk size | 1,000 characters |
| Configured chunk overlap | 200 characters |
| Embedding dimensions | 1,536 |
| Embedding model | text-embedding-3-small |

## 2. Retrieval-Augmented Generation

The RAG pipeline retrieves relevant document chunks using semantic similarity and supplies them as context to the language model.

![RAG Architecture](/assets/images/car-manual-rag-assistant/rag_architecture.png)

The system uses dense vector retrieval to select the five most relevant chunks for each question. GPT-4.1-mini generates an answer using the retrieved information.

Basic guardrails include context-grounded prompting, citation validation, fallback responses and instructions to preserve important safety warnings.

## 3. Interactive Application

A Streamlit web application provides a simple interface for submitting questions and receiving answers with source page citations.

![Streamlit Application](/assets/images/car-manual-rag-assistant/application_screenshot.png)

The application demonstrates the integration of document retrieval, language model generation and citation handling within a functional user interface.

## 4. Retrieval Performance Evaluation

A domain-specific reference dataset containing 20 questions, reference answers and corresponding PDF page numbers was constructed from the original manual.

| Evaluation Metric | Result |
|---|---:|
| Hit Rate@5 | 0.8500 |
| Recall@5 | 0.8500 |
| Mean Reciprocal Rank@5 | 0.6867 |
| Mean Retrieval Latency | 0.3535 seconds |

![Retrieval Performance](/assets/images/car-manual-rag-assistant/retrieval_performance.png)

The reference page was successfully retrieved among the top five document chunks for 17 out of 20 questions.

## 5. Ragas Evaluation

The quality of retrieved context and generated answers was evaluated using four Ragas metrics.

| Evaluation Metric | Mean Score |
|---|---:|
| Faithfulness | 0.9425 |
| Answer Relevancy | 0.7407 |
| Context Precision | 0.7772 |
| Context Recall | 0.9000 |

![Ragas Evaluation](/assets/images/car-manual-rag-assistant/ragas_evaluation.png)

The results demonstrate strong grounding in the retrieved context and good context coverage, with opportunities to improve answer relevancy and retrieval precision.

These historical evaluation results were obtained from the original dense RAG implementation. The application was subsequently simplified while retaining the same embedding model, vector database and dense retrieval logic.

## Key Achievements

- Developed an end-to-end document-based RAG application.
- Processed 640 PDF pages into 1,364 searchable document chunks.
- Implemented persistent vector storage and semantic retrieval.
- Integrated context-grounded LLM generation with PDF page citations.
- Constructed a domain-specific evaluation dataset.
- Applied traditional retrieval metrics and LLM-based RAG evaluation.
- Developed an interactive Streamlit application.

## Limitations

The evaluation is based on a single vehicle owner's manual and a small reference dataset. The historical evaluation has not been repeated following implementation simplification.

Automated evaluation and citation validation do not guarantee factual correctness. Technical diagrams and images within the manual are not processed.

## Technologies and Skills

- Python and Jupyter Notebook
- Retrieval-Augmented Generation (RAG)
- LangChain and OpenAI API
- PyMuPDF and document preprocessing
- Semantic embeddings and vector similarity search
- Chroma vector database
- Prompt engineering and basic guardrails
- Retrieval evaluation and Ragas
- LLM-as-a-Judge evaluation
- Streamlit application development
- Matplotlib and data visualisation