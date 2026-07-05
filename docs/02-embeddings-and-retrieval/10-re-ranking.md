---

title: Re-ranking
description: Learn how re-ranking improves Retrieval-Augmented Generation (RAG) by selecting the most relevant documents after the initial retrieval step.
difficulty: Intermediate
estimated_reading_time: 15 minutes
prerequisites:

* Retrieval
* Hybrid Search
  last_updated: July 2026

---

# Re-ranking

## Overview

Re-ranking is a second-stage retrieval process that improves the quality of retrieved documents before they are sent to the Large Language Model (LLM).

Instead of relying only on the similarity scores returned by the vector database, a re-ranking model re-evaluates the retrieved documents and produces a more accurate ranking.

Re-ranking improves the relevance of the final context, leading to higher-quality responses in Retrieval-Augmented Generation (RAG) systems.

---

## Learning Objectives

After completing this chapter, you should be able to:

* Explain what re-ranking is.
* Understand why re-ranking is used in RAG.
* Differentiate retrieval from re-ranking.
* Identify common re-ranking models.
* Answer interview questions related to re-ranking.

---

## Why Do We Need Re-ranking?

Vector databases retrieve documents based on embedding similarity.

However, the most similar embedding is not always the most relevant answer.

For example:

**User Query**

> "How do I reset my corporate VPN password?"

Initial retrieval may return:

1. VPN setup guide
2. Password policy
3. Corporate VPN password reset guide
4. VPN troubleshooting
5. IT support contacts

Although all documents are related, only one directly answers the user's question.

A re-ranking model evaluates the retrieved documents together with the user's query and produces a better ranking before passing the final Top-K documents to the LLM.
---

## How Re-ranking Works

A RAG system typically retrieves more documents than it ultimately sends to the LLM.

For example:

* Initial Retrieval: Top 20 documents
* Re-ranking: Rank those 20 documents by relevance
* Final Context: Top 5 documents

The re-ranking model analyzes both the user query and each retrieved document together, producing a more accurate relevance score than vector similarity alone.

---

## Retrieval vs Re-ranking

| Feature        | Retrieval                    | Re-ranking                                 |
| -------------- | ---------------------------- | ------------------------------------------ |
| Purpose        | Retrieve candidate documents | Improve the ranking of retrieved documents |
| Input          | User query                   | User query + retrieved documents           |
| Speed          | Fast                         | Slower                                     |
| Typical Models | Embedding models             | Cross-encoder models                       |
| Output         | Top-K candidate documents    | Better-ranked Top-K documents              |

---

## Re-ranking Workflow

```text
                  User Query
                       │
                       ▼
                Initial Retrieval
                       │
                       ▼
              Top 20 Documents
                       │
                       ▼
               Re-ranking Model
                       │
                       ▼
              Relevance Scores
                       │
                       ▼
               Top 5 Documents
                       │
                       ▼
                       LLM
                       │
                       ▼
                Final Response
```

---

## Common Re-ranking Models

Some commonly used re-ranking models include:

* BAAI/bge-reranker-base
* BAAI/bge-reranker-large
* Cohere Rerank
* Jina AI Reranker
* Cross-Encoder models from Sentence Transformers

These models compare the query and document together, making them more accurate than embedding similarity alone.
---

## Advantages

* Improves the relevance of retrieved documents.
* Reduces irrelevant context sent to the LLM.
* Improves answer quality in RAG systems.
* Works well with both dense retrieval and Hybrid Search.
* Especially useful for enterprise knowledge bases.

---

## Limitations

* Adds an extra inference step.
* Increases response latency.
* Consumes additional compute resources.
* May increase operational cost in high-throughput systems.

---

## Production Best Practices

* Retrieve more documents than you intend to send to the LLM (for example, retrieve Top 20 and re-rank to Top 5).
* Use re-ranking only when retrieval quality justifies the additional latency.
* Benchmark different re-ranking models using representative queries.
* Measure both retrieval quality and end-to-end response latency.
* Cache frequently used results when appropriate.

---

## Common Mistakes

* Sending all retrieved documents directly to the LLM.
* Re-ranking only one or two documents.
* Ignoring the latency introduced by the re-ranking model.
* Assuming a larger embedding model eliminates the need for re-ranking.
* Evaluating only retrieval accuracy without measuring user-facing response quality.

---

## Interview Scenario

**Interviewer:**

> Your vector database already returns the Top 10 most similar documents. Why would you still need a re-ranking model?

**Expected Answer:**

Vector similarity retrieves documents based on embedding proximity, but semantic similarity does not always correspond to the most relevant answer. A re-ranking model evaluates the user query and each retrieved document together, producing a more accurate relevance score. This improves the quality of the final context provided to the LLM, often resulting in more accurate responses.

---

## Interview Questions

### Beginner

1. What is re-ranking?
2. Why is re-ranking used in RAG?
3. What is the difference between retrieval and re-ranking?

### Intermediate

1. Why are cross-encoder models commonly used for re-ranking?
2. When should re-ranking be added to a RAG pipeline?
3. How many documents should typically be re-ranked?

### Advanced

1. What are the trade-offs between retrieval quality and latency when using re-ranking?
2. How would you evaluate whether a re-ranking model improves a production RAG system?
3. In which situations would you avoid using a re-ranking stage?

---

## Summary

Re-ranking is a second-stage retrieval technique that improves the ordering of documents returned by the initial retrieval step. By using a dedicated re-ranking model, RAG systems provide more relevant context to the LLM, leading to better response quality while balancing additional latency and computational cost.

---

## What's Next?

The next chapter covers **Metadata Filtering**, which allows RAG systems to narrow the search space using structured attributes such as department, language, author, document type, region, or publication date before or during retrieval.
