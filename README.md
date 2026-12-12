# Multi-Phase Information Retrieval & Document Ranking Engine

An end-to-end **Information Retrieval (IR) and search engine** built in Python, implementing text preprocessing, inverted index construction, vector-space TF-IDF ranking, and query evaluation across multi-stage retrieval pipelines.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat&logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/Domain-Information%20Retrieval%20%26%20NLP-2EA44F?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)

---

## Overview

Modern search and retrieval-augmented pipelines rely on fast lexical indexing and mathematical relevance scoring. This repository implements a three-phase Information Retrieval system from scratch—taking raw document corpora through linguistic normalization, inverted index storage, ranked retrieval, and relevance benchmarking:

- **Phase 1 — Text Processing & Inverted Index:** Tokenizes raw documents, removes stopwords, applies stemming/lemmatization, and builds positional/frequency inverted indices for fast term lookup.
- **Phase 2 — Ranked Retrieval (Vector Space & TF-IDF):** Weights terms using sublinear TF-IDF schemes, computes cosine similarity between query and document vectors, and ranks top-$k$ candidate results using heap-based retrieval.
- **Phase 3 — Advanced Ranking & Document Organization:** Extends core retrieval with champion lists / index pruning, document clustering or classification, and query refinement for improved precision and latency.

---

## Architecture & Pipeline

```text
Raw Document Corpus
        │
        ▼
[Phase 1: Preprocessing & Indexing]
  ├── Tokenization, Case Folding & Stopword Filtering
  ├── Stemming / Lemmatization
  └── Inverted Index Construction (Term → Posting Lists + TF)
        │
        ▼
[Phase 2: Vector Space Retrieval]
  ├── TF-IDF Weighting & L2 Document Normalization
  ├── Query Vectorization
  └── Cosine Similarity Scoring & Top-K Ranking
        │
        ▼
[Phase 3: Optimization & Evaluation]
  ├── Index Pruning / Clustering / Query Refinement
  └── Precision@K, Recall & Query Latency Benchmarking
```

---

## Quickstart

### 1. Clone the repository
git clone [https://github.com/SabaJazi/IR-Engine.git](https://github.com/SabaJazi/IR-Engine.git)
cd IR-Engine

### 2. Install dependencies
pip install numpy pandas scikit-learn nltk jupyter

### 3. Launch notebooks
jupyter notebook



