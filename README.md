# GraphRAG — Knowledge Graph for Oil & Gas Industry  
**Author:** Serikbay Amirkhan  
**Date:** October 2025  
**Base Model:** Gemma-3-27B-IT (LLM for Triplet Extraction)

---

## 1. Project Overview

The **GraphRAG ** system is designed to extract structured knowledge from large unstructured oil and gas documents (laws, reports, technical literature).  
It combines deep language models, vector embeddings, and graph databases to transform textual data into a **knowledge graph** that supports semantic retrieval and reasoning.

The system processes domain-specific PDFs and converts them into a connected network of entities and relationships.  
Each node represents an entity such as a company, field, or law; each edge describes how these entities are related (e.g., *produces*, *regulated by*, *located in*).

---

## 2. System Architecture

The pipeline consists of the following key stages:

| Stage | Description |
|--------|--------------|
| **PDF Extraction & Chunking** | Source documents are split into semantically coherent chunks for processing. |
| **LLM Triplet Extraction (Gemma-3-27B)** | Triplets in the format *(subject, predicate, object)* are extracted from each chunk using a large language model. |
| **Triplet Cache & Cleaning** | Duplicate and uninformative triplets are filtered and stored in JSON caches for reuse. |
| **Graph Building (NetworkX)** | Triplets are merged into a knowledge graph with metadata such as document source and page number. |
| **Ontology Typing (KMeans + SentenceTransformer)** | Entities are grouped into semantic clusters and labeled according to domain categories. |
| **Fusion Retrieval (BM25 + Embeddings)** | A hybrid search retrieves relevant nodes and edges by combining symbolic and vector similarity. |
| **Answer Generation (LLM)** | The system composes final natural language answers with referenced sources. |
| **Evaluation (Cosine, ROUGE, BLEU)** | Model performance is measured based on semantic and lexical similarity. |

---

## 3. Example Queries and Answers

| Question | Generated Answer | Metrics |
|-----------|------------------|----------|
| What are the main oil fields in Kazakhstan? | The main oil fields are **Kashagan** and **Karachaganak** (Kazakhstan2022.pdf, p.39). | Cosine: 0.84 |
| What is the function of drilling mud? | Drilling mud removes cuttings and provides pressure control (Speight, 2019, p.12). | Cosine: 0.74 |
| Which laws regulate oil extraction in Kazakhstan? | Oil extraction is regulated by the *Subsoil and Subsoil Use Code* and related government resolutions (law.pdf, p.64). | Cosine: 0.68 |

---

## 4. Graph Structure Description

The resulting knowledge graph integrates thousands of entities and relations, forming an interconnected semantic network.  
Each entity (node) represents a concept such as an oil field, company, or process, while each edge represents a relation between them.

Example extracted triplets:
("KazMunayGas", operates_in, "Kazakhstan")
("Crude oil", transported_by, "Pipeline")
("Petroleum reserves", classified_as, "Proven reserves")


Each relation stores metadata such as:
- source document name and page number,
- category (theory, law, analytics),
- contextual relevance and confidence.

The graph is implemented using **NetworkX**, with visualization through **vis.js**, allowing exploration of relationships between technical, legal, and industrial entities.

---

## 5. Evaluation Metrics

| Metric | Average Value |
|---------|----------------|
| Cosine Similarity | 0.74 |
| ROUGE-1 F1 | 0.26 |
| ROUGE-L F1 | 0.19 |
| BLEU Score | 0.03 |

These metrics show stable alignment between model-generated answers and human references, confirming that GraphRAG effectively extracts and retrieves relevant information from technical corpora.

---

## 6. Possible Improvements

Several future improvements can enhance the system’s accuracy and interpretability:

1. **Edge-based Reranking** — prioritize nodes and connections based on edge weights or node degree centrality.  
2. **Ontology-aware Embeddings** — use pre-trained vector models aligned with oil & gas ontologies for better semantic clustering.  
3. **Dynamic Graph Updates** — automatically integrate new documents into the graph without full reprocessing.  
4. **LLM Reranker** — add a reranking stage before answer generation for context refinement.

---

## 7. License and Author

This project was developed for research and educational purposes within the field of AI-assisted knowledge extraction.  
**Author:** Serikbay Amirkhan  
© 2025 KBTU / Bank CenterCredit
All rights reserved.
