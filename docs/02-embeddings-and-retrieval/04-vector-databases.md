---

title: Vector Databases
description: Learn what vector databases are, how they work internally, and why they are essential for Retrieval-Augmented Generation (RAG) and AI applications.
difficulty: Intermediate
estimated_reading_time: 20 minutes
prerequisites:

* What are Embeddings?
* Embedding Models
* Similarity Search
  last_updated: July 2026

---

# Vector Databases

## Overview

A vector database is a specialized database designed to store, index, and retrieve high-dimensional vectors efficiently.

Unlike traditional relational databases, which search structured records using SQL, vector databases search embeddings using similarity search algorithms to find the nearest vectors.

They form the foundation of modern Retrieval-Augmented Generation (RAG), semantic search, recommendation systems, image search, and AI assistants.

---

## Learning Objectives

After completing this chapter, you should be able to:

* Explain what a vector database is.
* Understand why traditional databases are not sufficient for vector search.
* Describe how vector databases work internally.
* Explain indexing algorithms such as HNSW and IVF at a high level.
* Answer common interview questions on vector databases.

---

## Why Do We Need Vector Databases?

Modern AI applications generate millions or even billions of embeddings.

Searching every vector one by one (brute-force search) becomes computationally expensive and introduces high latency.

Vector databases solve this problem by:

* Storing embeddings efficiently.
* Building specialized indexes for fast retrieval.
* Supporting approximate nearest neighbor (ANN) search.
* Returning the Top-K most similar vectors with low latency.
* Scaling to millions or billions of vectors.
---

## Traditional Databases vs Vector Databases

Traditional databases are designed to retrieve structured records using exact matching.

For example:

```sql
SELECT * FROM employees
WHERE employee_id = 101;
```

The database searches for an exact value.

This approach works well for structured data but is not suitable for semantic search.

Suppose a user asks:

> "How do I recover my account?"

The relevant document may contain:

> "Forgot your password? Follow these recovery steps."

Although both sentences have the same meaning, there is no exact keyword match.

Traditional databases cannot efficiently solve this problem.

Vector databases retrieve information based on semantic similarity instead of exact text matching.

---

## Comparison

| Feature          | Traditional Database  | Vector Database          |
| ---------------- | --------------------- | ------------------------ |
| Data Type        | Structured records    | High-dimensional vectors |
| Search Method    | Exact matching        | Similarity search        |
| Query Language   | SQL                   | Vector similarity search |
| Primary Use Case | Business applications | AI and semantic search   |
| Optimized For    | Structured data       | Embeddings               |

---

## How a Vector Database Works

A vector database typically follows these steps:

1. Convert documents into embeddings.
2. Store the embeddings together with metadata.
3. Build an efficient vector index.
4. Convert the user's query into an embedding.
5. Perform similarity search using the index.
6. Return the Top-K most relevant vectors.

Unlike relational databases, vector databases optimize for nearest-neighbor search instead of exact lookups.
---

## Vector Database Architecture

```text
                    Documents
                        │
                        ▼
               Embedding Model
                        │
                        ▼
                 Embedding Vectors
                        │
                        ▼
                Vector Database
          ┌──────────┼──────────┐
          │          │          │
          ▼          ▼          ▼
      Metadata     Index      Storage
          │          │
          └──────┬───┘
                 ▼
        Similarity Search
                 │
                 ▼
        Top-K Relevant Results
                 │
                 ▼
                LLM
                 │
                 ▼
           Final Response
```

---

## Core Components

A vector database consists of the following components:

### Embedding Storage

Stores high-dimensional embedding vectors generated from documents, images, audio, or code.

---

### Metadata Store

Stores additional information associated with each vector.

Examples include:

* Document ID
* Source
* Author
* Timestamp
* Category
* Tags

Metadata enables filtering before or after similarity search.

---

### Vector Index

The index enables fast nearest-neighbor search.

Instead of comparing every vector (brute-force search), the index reduces the search space and significantly improves retrieval speed.

Common indexing algorithms include:

* HNSW
* IVF
* Product Quantization (PQ)

These algorithms will be covered in the next chapter.

---

### Similarity Search Engine

This component compares the query vector against indexed vectors using similarity metrics such as:

* Cosine Similarity
* Dot Product
* Euclidean Distance

It returns the Top-K nearest vectors.

---

### Query Interface

Receives user queries, converts them into embeddings, executes similarity search, and returns the most relevant results to the application.
---

## Internal Search Pipeline

The following steps describe how a vector database processes a user query.

### Step 1: User Query

A user submits a natural language query.

Example:

> "How do I reset my password?"

---

### Step 2: Query Embedding

The same embedding model used during indexing converts the query into a dense vector.

```text
User Query
      │
      ▼
Embedding Model
      │
      ▼
 Query Vector
```

---

### Step 3: Metadata Filtering (Optional)

If metadata filters are provided, the search space is reduced before similarity search.

Examples:

* Language = English
* Department = Finance
* Year = 2025

Filtering improves both retrieval quality and search performance.

---

### Step 4: Vector Index Search

The vector database searches the index instead of scanning every vector.

Depending on the database, the search may use algorithms such as:

* HNSW
* IVF
* Product Quantization (PQ)

These algorithms quickly identify the nearest candidate vectors.

---

### Step 5: Similarity Calculation

The candidate vectors are ranked using a similarity metric such as:

* Cosine Similarity
* Dot Product
* Euclidean Distance

The database returns the Top-K most relevant vectors.

---

### Step 6: Return Results

The retrieved vectors, along with their metadata, are returned to the application.

In a RAG pipeline, these documents are added to the prompt before sending the request to the LLM.
---

## Exact Search vs Approximate Nearest Neighbor (ANN)

When searching vectors, there are two main approaches.

### Exact Search

Exact search compares the query vector with every vector stored in the database.

```text
Query Vector
      │
      ▼
Compare with Vector 1
Compare with Vector 2
Compare with Vector 3
...
Compare with Vector N
      │
      ▼
Return Top-K Results
```

#### Advantages

* Highest possible accuracy.
* Guarantees the true nearest neighbors.
* Easy to understand and implement.

#### Limitations

* Very slow for large datasets.
* Computationally expensive.
* Not suitable for millions or billions of vectors.

---

### Approximate Nearest Neighbor (ANN)

Approximate Nearest Neighbor (ANN) search avoids comparing every vector.

Instead, it uses specialized indexing algorithms to quickly locate vectors that are likely to be the nearest neighbors.

Examples of ANN indexing algorithms include:

* HNSW (Hierarchical Navigable Small World)
* IVF (Inverted File Index)
* Product Quantization (PQ)

These algorithms trade a small amount of accuracy for a significant improvement in search speed.

---

## Exact Search vs ANN

| Feature                     | Exact Search | ANN Search  |
| --------------------------- | ------------ | ----------- |
| Accuracy                    | Highest      | Very High   |
| Speed                       | Slow         | Fast        |
| Scalability                 | Poor         | Excellent   |
| Suitable for Large Datasets | No           | Yes         |
| Production Usage            | Rare         | Very Common |

---

## Why ANN Is Used in Production

Consider a vector database containing 100 million document embeddings.

Performing an exact comparison against every vector for each query would introduce unacceptable latency.

ANN algorithms reduce the search space dramatically, allowing systems to return highly relevant results in milliseconds while maintaining excellent retrieval quality.

This is why modern vector databases rely on ANN indexing rather than brute-force search.
