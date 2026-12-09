---
title: "Hybrid Retrieval-Augmented Generation (Hybrid RAG)"
excerpt: "A research-informed no-code demonstration combining BM25, semantic search and Reciprocal Rank Fusion using Jiva.ai."
category: Generative AI and LLMs
mathjax: true
header:
  teaser: /assets/images/hybrid-rag/hybrid_rag_retrieval_flow.png
---

## Overview

This project demonstrates a hybrid Retrieval-Augmented Generation (RAG)
system implemented using Jiva.ai, a no-code AI platform.

The approach combines BM25 keyword retrieval with vector-based semantic
search to capture both exact keyword matches and semantically relevant
information.

Reciprocal Rank Fusion (RRF) combines the two retrieval rankings, and
the highest-ranked document chunks are passed to a large language model
(LLM) for answer generation.

The project is a research-informed proof of concept demonstrated using
a technical document on smart manufacturing.

## Research Foundation

This project was inspired by Akarsu et al. (2026), who investigated
different retrieval strategies using a benchmark containing 7,318
financial documents and 23,088 queries.

Their published results demonstrate the potential benefit of combining
keyword-based and semantic retrieval.

| Retrieval Method | Recall@5 |
|---|---:|
| Dense Retrieval | 58.7% |
| BM25 | 64.4% |
| Hybrid Retrieval (RRF) | **69.5%** |
| Hybrid Retrieval + Neural Reranking | 81.6% |

The hybrid approach improved Recall@5 by 5.1 percentage points over
BM25 and 10.8 percentage points over dense retrieval.

This project applies the hybrid retrieval principle using Jiva.ai.
The figures above are published research results, not results obtained
from this demonstration. Neural reranking was not implemented.

**Reference:** Akarsu et al. (2026).
[From BM25 to Corrective RAG: Benchmarking Retrieval Strategies
for Text-and-Table Documents](https://arxiv.org/abs/2604.01733).

![Hybrid RAG Technical Poster](/assets/images/hybrid-rag/hybrid_rag_poster.jpg)

*Figure 1. Research foundation and technical principles of hybrid retrieval.*

## Technical Implementation

### BM25 Keyword Retrieval

BM25 ranks document chunks based on query term frequency, inverse
document frequency and document length normalisation.

$$
\operatorname{BM25}(D,Q)=
\sum_{q\in Q}
\operatorname{IDF}(q)
\frac{f(q,D)(k_1+1)}
{f(q,D)+k_1\left(1-b+b\frac{|D|}{avgdl}\right)}
$$

The inverse document frequency formulation used in the initial
implementation was:

$$
\operatorname{IDF}(q)=
\ln\left(\frac{N-n(q)+0.5}{n(q)+0.5}\right)
$$

| Symbol | Description |
|---|---|
| $D$ | Document chunk |
| $Q$ | User query |
| $q$ | Individual query term |
| $f(q,D)$ | Term frequency within the chunk |
| $N$ | Total number of chunks |
| $n(q)$ | Number of chunks containing the query term |
| $\lvert D\rvert$ | Chunk length |
| $avgdl$ | Average chunk length |
| $k_1$ | Term frequency saturation parameter |
| $b$ | Length normalisation parameter |

BM25 was implemented using Direct SQL within Jiva.ai's Talk to Table
node, including:

- Text normalisation and tokenisation.
- Term frequency and document frequency calculations.
- Document length statistics.
- BM25 scoring and ranking.
- Dynamic user query processing.

The initial implementation used $k_1=1.5$ and $b=0.75$.

The final hybrid retrieval workflow retrieved up to 50 BM25
candidates before rank fusion.

### Semantic Retrieval

The Smart Factory document was divided into text chunks and indexed
using Jiva.ai's vector database functionality.

Unlike BM25, semantic retrieval uses vector representations of text
to identify relevant information even when the query and document
use different terminology.

At query time, the semantic retrieval branch returns up to 50
ranked document chunks.

Both the BM25 and semantic retrieval results are then passed to
the Reciprocal Rank Fusion stage, where their rankings are combined
using unique chunk identifiers.

### Reciprocal Rank Fusion (RRF)

BM25 and semantic retrieval produce relevance scores on different
numerical scales. RRF combines their ranking positions rather than
their original scores, avoiding the need for score normalisation.

The RRF score for a document chunk is calculated as:

$$
\operatorname{RRF}(d)=
\sum_{r\in R}\frac{1}{k+r(d)}
$$

Where:

- $d$ is a retrieved document chunk.
- $R$ is the set of retrieval rankings.
- $r(d)$ is the rank of the chunk within a retrieval ranking.
- $k$ is a smoothing constant.

For a chunk appearing in both retrieval rankings:

$$
\operatorname{RRF}(d)=
\frac{1}{60+r_{\mathrm{BM25}}(d)}
+
\frac{1}{60+r_{\mathrm{Vector}}(d)}
$$

A retrieval method contributes to the score only when the chunk
appears in its ranked results.

RRF was implemented using SQL, combining results through unique
chunk identifiers.

| Parameter | Value |
|---|---:|
| BM25 candidate limit | 50 |
| Semantic retrieval candidate limit | 50 |
| RRF smoothing constant | 60 |
| Final Top-k | Configurable (5 in the demonstration) |

#### Worked Example

For a document chunk ranked first by both BM25 and semantic
retrieval, the fused score is:

$$
\operatorname{RRF}(d)=
\frac{1}{60+1}+\frac{1}{60+1}
=0.032787
$$

The fused results are sorted in descending order of RRF score,
and the highest-ranked unique chunks are selected for LLM-based
answer generation.

### Hybrid Retrieval Validation

The hybrid retrieval workflow was tested using the query:

**Query:** "machine learning algorithms"

Both retrieval branches returned up to 50 candidates, with the
final fused results limited to five unique document chunks.

| Final Rank | BM25 Rank | Semantic Rank | RRF Score |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 0.032787 |
| 2 | 2 | 10 | 0.030415 |
| 3 | 3 | 19 | 0.028531 |
| 4 | 5 | 17 | 0.028372 |
| 5 | 4 | 25 | 0.027390 |

The chunk originally ranked fifth by BM25 moved into fourth
position after rank fusion because of its stronger semantic ranking.

This demonstrates how both retrieval methods contribute to the
final ranking.

Functional validation confirmed:

- Correct RRF score calculations.
- Correct ranking in descending score order.
- No duplicate document chunks.
- Configurable Top-k selection.

These results demonstrate correct fusion behaviour rather than
a measured improvement in retrieval relevance.

## Workflow Architecture

![Hybrid RAG Architecture](/assets/images/hybrid-rag/hybrid_rag_retrieval_flow.png)

*Figure 2. Hybrid retrieval and Reciprocal Rank Fusion.*

The implementation separates document ingestion, hybrid retrieval
and answer generation into modular Jiva.ai workflows.

The main stages are:

1. Document extraction, chunking and indexing.
2. BM25 keyword retrieval and vector-based semantic retrieval.
3. Reciprocal Rank Fusion and Top-k selection.
4. Integration of retrieved context with the user query.
5. LLM-based answer generation.

![Jiva Document Indexing Workflow](/assets/images/hybrid-rag/hybrid_rag_indexing_workflow.png)

*Figure 3. Document preprocessing, BM25 indexing and vector database indexing implemented in Jiva.ai.*

### LLM Answer Generation

A separate answer-generation workflow connects to the Hybrid Retrieval
workflow using Jiva.ai's Linked Workflow (LWF) functionality.

The user query and configurable Top-k value are passed to the
retrieval workflow.

The retrieved document chunks are converted into text using the
Table to Text node. Prompt Builder and Join Text nodes combine
the retrieved context with the original query.

The resulting prompt is passed to Jiva.ai's GPT Text node for
answer generation, with the generated answer returned through
a Text API Response node.

This modular design separates retrieval, context preparation
and answer generation.

## Demonstration and Results

The end-to-end Hybrid RAG workflow was demonstrated using a
Smart Factory document and the following technical question:

**What are the main causes of spindle vibration in CNC machines?**

The workflow combined BM25 and semantic retrieval using RRF,
selected the five highest-ranked document chunks and supplied
their content to an LLM for answer generation.

Functional testing verified:

- BM25 keyword retrieval and semantic retrieval.
- RRF score calculations and ranking order.
- Duplicate handling and Top-k selection.
- Integration of retrieved context with LLM answer generation.

The demonstration established the feasibility of implementing
hybrid RAG using Jiva.ai's no-code workflow components and SQL.

## Limitations

- The demonstration used a limited technical document corpus.
- Retrieval relevance was not evaluated against labelled data.
- Retrieval parameters were not systematically optimised.
- LLM answer quality was not quantitatively evaluated.
- Neural reranking and Corrective RAG were not implemented.

The project is a research-informed proof of concept rather than
an independently benchmarked or production-scale RAG system.

## Technologies and Skills

- **Platform:** Jiva.ai (no-code AI workflows).
- **SQL:** Text processing, corpus statistics, BM25 scoring and rank fusion.
- **Information Retrieval:** BM25, semantic search and Reciprocal Rank Fusion.
- **Generative AI:** Vector databases, context integration and LLM-based
  answer generation.
- **Workflow Design:** Modular document ingestion, retrieval and generation.
- **Applied Research:** Translation of published research into a functional
  proof of concept.
- **Functional Validation:** Numerical score verification, ranking and
  duplicate handling.