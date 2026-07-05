---

title: Indexing Algorithms
description: Learn how vector databases use indexing algorithms such as HNSW, IVF, and Product Quantization (PQ) to perform fast similarity search.
difficulty: Intermediate
estimated_reading_time: 25 minutes
prerequisites:

* Similarity Search
* Vector Databases
  last_updated: July 2026

---

# Indexing Algorithms

## Overview

Searching every vector individually becomes computationally expensive as the number of embeddings grows.

To enable efficient similarity search, vector databases build specialized indexes that organize vectors for fast retrieval.

Instead of scanning every vector, these indexes quickly narrow down the search space and return the nearest candidates with minimal latency.

Modern vector databases commonly use Approximate Nearest Neighbor (ANN) indexing algorithms such as:

* Hierarchical Navigable Small World (HNSW)
* Inverted File Index (IVF)
* Product Quantization (PQ)

These algorithms provide an excellent balance between search speed, memory usage, and retrieval accuracy.

---

## Learning Objectives

After completing this chapter, you should be able to:

* Explain why vector indexing is required.
* Differentiate exact search from approximate search.
* Understand the purpose of HNSW, IVF, and PQ.
* Identify the trade-offs between indexing algorithms.
* Answer interview questions related to vector indexing.
---

## Why Are Indexing Algorithms Needed?

Consider a vector database containing 100 million embeddings.

If every query compares the query vector with all 100 million vectors, the search becomes computationally expensive and introduces high latency.

This approach is called **brute-force search**.

```text
Query Vector
      │
      ▼
Compare with Vector 1
Compare with Vector 2
Compare with Vector 3
...
Compare with Vector 100,000,000
      │
      ▼
Return Top-K Results
```

Although brute-force search provides the highest accuracy, it is impractical for large-scale production systems.

Indexing algorithms solve this problem by organizing vectors into efficient data structures, allowing the search engine to examine only a small subset of vectors while still returning highly relevant results.

---

## Exact Search vs Indexed Search

```text
Exact Search

Query
  │
  ▼
Compare with Every Vector
  │
  ▼
Top-K Results
```

```text
Indexed Search

Query
  │
  ▼
Vector Index
  │
  ▼
Nearest Candidates
  │
  ▼
Top-K Results
```

Indexed search significantly reduces latency and enables vector databases to scale to millions or billions of embeddings.

---

## Common Indexing Algorithms

The three most widely used indexing algorithms are:

* HNSW (Hierarchical Navigable Small World)
* IVF (Inverted File Index)
* Product Quantization (PQ)

Each algorithm optimizes a different combination of:

* Search speed
* Memory usage
* Retrieval accuracy
* Scalability

The following sections explain each algorithm in detail.
---

# HNSW (Hierarchical Navigable Small World)

## What is HNSW?

HNSW is an Approximate Nearest Neighbor (ANN) indexing algorithm used to perform fast similarity search on high-dimensional vectors.

Instead of comparing a query against every vector, HNSW organizes vectors into a multi-layer graph, allowing the search algorithm to quickly navigate toward the nearest neighbors.

Today, HNSW is one of the most widely used indexing algorithms in vector databases because it provides an excellent balance between search speed and retrieval accuracy.

---

## Why Do We Need HNSW?

Suppose a vector database stores 100 million embeddings.

Searching every embedding would be computationally expensive.

HNSW reduces the search space by intelligently traversing a graph instead of scanning every vector.

This significantly decreases search latency while maintaining very high retrieval quality.

---

## Key Idea

Imagine navigating a city.

Instead of visiting every street to reach your destination, you:

1. Take a highway.
2. Exit onto a major road.
3. Move onto smaller streets.
4. Reach the exact location.

HNSW follows a similar strategy.

It first searches broadly and then gradually narrows the search until it reaches the nearest vectors.

---

## Core Characteristics

* Graph-based indexing algorithm.
* Supports Approximate Nearest Neighbor (ANN) search.
* Very high search accuracy.
* Low query latency.
* Fast retrieval for large datasets.
* Widely used in production vector databases.
---

## How HNSW Works

HNSW organizes vectors into multiple graph layers.

* Upper layers contain fewer vectors and enable long-distance navigation.
* Lower layers contain more vectors and provide fine-grained search.
* The bottom layer contains all vectors.

Instead of checking every vector, the algorithm starts at the top layer and gradually moves downward until it reaches the nearest neighbors.

### HNSW Search Workflow

```text
                Entry Point
                     │
                     ▼
              Layer 3 (Sparse)
                     │
                     ▼
              Layer 2
                     │
                     ▼
              Layer 1
                     │
                     ▼
         Layer 0 (All Vectors)
                     │
                     ▼
        Nearest Neighbor Search
                     │
                     ▼
             Top-K Results
```

---

## Search Process

1. Start from the entry point at the highest layer.
2. Move to the neighboring node that is closest to the query.
3. Continue navigating until no closer neighbor is found.
4. Move down one layer.
5. Repeat the search.
6. Reach the bottom layer.
7. Return the Top-K nearest vectors.

Each lower layer performs a more detailed search than the layer above it.

---

## Why Is HNSW Fast?

Instead of comparing the query against every vector, HNSW explores only a small number of promising neighbors.

This dramatically reduces the number of distance calculations required.

As a result:

* Search latency is very low.
* Retrieval accuracy remains high.
* The algorithm scales efficiently to millions of vectors.

For these reasons, HNSW has become one of the most popular ANN indexing algorithms used in production vector databases.
---

# HNSW vs IVF vs Product Quantization (PQ)

The three most common indexing algorithms used in vector databases optimize different aspects of similarity search.

| Feature            | HNSW                         | IVF                   | Product Quantization (PQ)    |
| ------------------ | ---------------------------- | --------------------- | ---------------------------- |
| Index Type         | Multi-layer graph            | Cluster-based index   | Vector compression           |
| Search Speed       | Very Fast                    | Fast                  | Very Fast                    |
| Retrieval Accuracy | Very High                    | High                  | Moderate                     |
| Memory Usage       | High                         | Moderate              | Low                          |
| Scalability        | Excellent                    | Excellent             | Excellent                    |
| Index Build Time   | Higher                       | Moderate              | Moderate                     |
| Best Use Case      | High-quality semantic search | Large-scale retrieval | Memory-efficient deployments |

---

## When Should You Use HNSW?

Choose HNSW when:

* Retrieval quality is the highest priority.
* Low search latency is required.
* Memory usage is not the primary constraint.
* Building enterprise RAG systems.
* Deploying production AI assistants.

---

## When Should You Use IVF?

Choose IVF when:

* The dataset is extremely large.
* Faster indexing is required.
* Memory usage needs to be balanced with performance.
* Approximate retrieval quality is acceptable.

---

## When Should You Use Product Quantization (PQ)?

Choose PQ when:

* Storage cost is a major concern.
* The vector database contains hundreds of millions or billions of vectors.
* Reduced memory footprint is more important than maximum retrieval accuracy.
* Compressed vector storage is required.

---

## Interview Tip

A common interview question is:

> Which indexing algorithm is the best?

The correct answer is:

**There is no universally best indexing algorithm.**

The appropriate choice depends on the application's requirements, including:

* Retrieval accuracy
* Query latency
* Memory availability
* Dataset size
* Infrastructure cost

Production systems select the indexing strategy based on these trade-offs rather than using a single algorithm for every workload.
---

## Best Practices

* Select the indexing algorithm based on the application's latency, accuracy, and memory requirements.
* Benchmark multiple indexing strategies before deploying to production.
* Tune index parameters using representative production data.
* Periodically evaluate retrieval quality as the knowledge base grows.
* Monitor query latency and recall after deployment.

---

## Common Mistakes

* Assuming HNSW is always the best choice.
* Ignoring memory requirements when selecting an index.
* Evaluating only latency without measuring retrieval quality.
* Using brute-force search for large production datasets.
* Building an index without benchmarking different configurations.

---

## Interview Questions

### Beginner

1. What is a vector index?
2. Why are indexing algorithms required?
3. What problem does HNSW solve?

### Intermediate

1. Explain how HNSW works.
2. What is the difference between HNSW and IVF?
3. Why is brute-force search not practical for production systems?

### Advanced

1. How would you choose between HNSW, IVF, and PQ for a production RAG system?
2. What factors influence vector index performance?
3. How would you evaluate the quality of an indexing algorithm?

---

## Summary

Indexing algorithms enable vector databases to perform efficient Approximate Nearest Neighbor (ANN) search over millions or billions of vectors.

HNSW, IVF, and Product Quantization (PQ) each optimize different trade-offs between retrieval accuracy, query latency, memory usage, and scalability. Selecting the appropriate indexing strategy depends on the application's requirements rather than a single universally optimal algorithm.

---

## What's Next?

The next chapter explains the mathematical foundations of similarity search by covering:

* Cosine Similarity
* Dot Product
* Euclidean Distance

These metrics determine how vector databases measure the similarity between embeddings.
