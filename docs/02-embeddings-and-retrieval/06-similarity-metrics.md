---

title: Similarity Metrics
description: Learn how Cosine Similarity, Dot Product, and Euclidean Distance measure similarity between embeddings in vector databases.
difficulty: Intermediate
estimated_reading_time: 20 minutes
prerequisites:

* What are Embeddings?
* Similarity Search
  last_updated: July 2026

---

# Similarity Metrics

## Overview

Similarity metrics are mathematical techniques used to measure how similar two embedding vectors are.

When a user submits a query, the query is converted into an embedding. The vector database then compares this query embedding with stored document embeddings using a similarity metric.

The closer two vectors are, the more semantically similar they are considered to be.

Modern vector databases primarily use:

* Cosine Similarity
* Dot Product
* Euclidean Distance

---

## Learning Objectives

After completing this chapter, you should be able to:

* Explain why similarity metrics are required.
* Differentiate Cosine Similarity, Dot Product, and Euclidean Distance.
* Identify when each metric should be used.
* Answer common interview questions related to similarity metrics.

---

## Why Do We Need Similarity Metrics?

Embeddings are numerical vectors.

Simply storing vectors is not enough.

The system must determine which stored vectors are most similar to the user's query.

Similarity metrics provide a mathematical way to calculate how close two vectors are.

These scores allow vector databases to rank documents and return the most relevant results.

Without similarity metrics, semantic search would not be possible.
---

# Cosine Similarity

## What is Cosine Similarity?

Cosine Similarity measures the angle between two vectors instead of the physical distance between them.

If two vectors point in nearly the same direction, they have a high cosine similarity, indicating that they are semantically similar.

If the vectors point in different directions, their cosine similarity is lower.

Cosine Similarity is one of the most widely used similarity metrics in Retrieval-Augmented Generation (RAG) systems and vector databases.

---

## Intuition

Imagine two arrows starting from the same point.

* If both arrows point in the same direction, they are highly similar.
* If they point in opposite directions, they are very different.
* If they are perpendicular, they are unrelated.

Cosine Similarity measures this difference in direction.

It ignores the length (magnitude) of the vectors and focuses only on their orientation.

---

## Formula

For two vectors **A** and **B**:

```text
Cosine Similarity = (A · B) / (||A|| × ||B||)
```

Where:

* `A · B` = Dot Product of the vectors
* `||A||` = Magnitude of vector A
* `||B||` = Magnitude of vector B

---

## Range

| Cosine Similarity | Meaning                            |
| ----------------- | ---------------------------------- |
| 1                 | Exactly the same direction         |
| 0                 | No similarity (orthogonal vectors) |
| -1                | Opposite directions                |

In most embedding models used for semantic search, similarity scores are typically between **0 and 1** because embeddings are often normalized or naturally occupy a space where strongly negative similarities are uncommon.

---

## Why is Cosine Similarity Popular?

Cosine Similarity is preferred because it compares semantic direction rather than vector magnitude.

Two documents with similar meaning but different lengths can still have a high cosine similarity score.

This makes it well suited for:

* Semantic Search
* Retrieval-Augmented Generation (RAG)
* Question Answering
* Recommendation Systems
* Document Retrieval
---

# Dot Product

## What is Dot Product?

The Dot Product measures the similarity between two vectors by considering both their direction and magnitude.

Unlike Cosine Similarity, the Dot Product is influenced by the length of the vectors.

Vectors with similar directions and larger magnitudes generally produce higher dot product values.

---

## Formula

For two vectors **A** and **B**:

```text
Dot Product = A · B = Σ(Ai × Bi)
```

---

## When is Dot Product Used?

Dot Product is commonly used when embedding vectors are normalized during training or when the embedding model is specifically optimized for dot product similarity.

Many modern embedding models are trained with dot product as the optimization objective.

Typical applications include:

* Vector Databases
* Semantic Search
* Recommendation Systems
* Large-scale Retrieval Systems

---

## Advantages

* Computationally efficient.
* Well suited for normalized embeddings.
* Widely supported by vector databases.

---

## Limitations

* Sensitive to vector magnitude.
* Can produce misleading similarity scores if vectors are not normalized.

---

# Euclidean Distance

## What is Euclidean Distance?

Euclidean Distance measures the straight-line distance between two vectors in a multi-dimensional space.

Unlike Cosine Similarity, smaller values indicate greater similarity.

If two vectors are close together, the Euclidean Distance between them is small.

---

## Formula

For two vectors **A** and **B**:

```text
Euclidean Distance = √Σ(Ai − Bi)²
```

---

## When is Euclidean Distance Used?

Euclidean Distance is commonly used when the absolute distance between vectors is important.

Typical applications include:

* Clustering
* Image Processing
* Computer Vision
* Scientific Computing

It is used less frequently than Cosine Similarity in modern Retrieval-Augmented Generation (RAG) systems.

---

## Advantages

* Easy to understand.
* Measures actual geometric distance.
* Effective for many clustering algorithms.

---

## Limitations

* Sensitive to vector magnitude.
* Performance degrades in very high-dimensional spaces (the "curse of dimensionality").
* Often less suitable for semantic search than Cosine Similarity.
---

## Comparison of Similarity Metrics

| Feature                         | Cosine Similarity                  | Dot Product                      | Euclidean Distance               |
| ------------------------------- | ---------------------------------- | -------------------------------- | -------------------------------- |
| Measures                        | Angle between vectors              | Direction and magnitude          | Straight-line distance           |
| Considers Magnitude             | No                                 | Yes                              | Yes                              |
| Best For                        | Semantic Search, RAG               | Normalized embeddings, Retrieval | Clustering, Geometry-based tasks |
| Output                          | -1 to 1 (often 0 to 1 in practice) | Unbounded                        | 0 to ∞                           |
| Higher Value Means More Similar | Yes                                | Yes                              | No (smaller is better)           |

---

## Which Metric Should You Use?

There is no universally best similarity metric.

Choose based on your embedding model and application.

| Use Case                             | Recommended Metric               |
| ------------------------------------ | -------------------------------- |
| Semantic Search                      | Cosine Similarity                |
| Retrieval-Augmented Generation (RAG) | Cosine Similarity                |
| OpenAI Embeddings                    | Cosine Similarity or Dot Product |
| Sentence Transformers                | Cosine Similarity                |
| Clustering                           | Euclidean Distance               |
| Recommendation Systems               | Cosine Similarity or Dot Product |

Always follow the recommendations provided by the embedding model. Many embedding models are trained using a specific similarity objective, and using the recommended metric generally produces the best retrieval quality.

---

## Best Practices

* Use the similarity metric recommended by the embedding model.
* Keep the same metric for both indexing and querying.
* Benchmark retrieval quality on representative data.
* Normalize embeddings when required by the model.
* Evaluate both latency and retrieval accuracy before deployment.

---

## Common Mistakes

* Assuming Cosine Similarity is always the best choice.
* Using different similarity metrics during indexing and querying.
* Ignoring the embedding model's recommendations.
* Comparing similarity metrics without benchmarking.
* Optimizing only for speed while ignoring retrieval quality.

---

## Interview Questions

### Beginner

1. What is Cosine Similarity?
2. Why is Cosine Similarity commonly used in RAG?
3. What is the difference between Cosine Similarity and Euclidean Distance?

### Intermediate

1. When would you use Dot Product instead of Cosine Similarity?
2. Why do some embedding models require normalized vectors?
3. Which similarity metric would you choose for semantic search, and why?

### Advanced

1. How does vector normalization affect similarity calculations?
2. Why can Euclidean Distance perform poorly in high-dimensional spaces?
3. How would you decide which similarity metric to use in a production RAG system?

---

## Summary

Similarity metrics determine how vector databases measure the relationship between embeddings.

Cosine Similarity is the most common choice for semantic search and Retrieval-Augmented Generation because it focuses on the direction of vectors rather than their magnitude.

Dot Product is efficient for models trained with dot-product objectives, while Euclidean Distance is commonly used in clustering and geometry-based applications.

Selecting the appropriate similarity metric depends on the embedding model, the application, and the desired trade-off between retrieval quality and computational efficiency.
