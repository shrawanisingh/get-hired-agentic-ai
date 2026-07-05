# HNSW Research Notes

## Objective

Understand HNSW deeply enough to explain it from first principles, answer senior-level interview questions, and describe how it is used in production vector databases.

---

## Questions to Answer

### Fundamentals

* What is HNSW?
* Why was HNSW created?
* What problem does it solve?
* Why is brute-force search slow?

### Internal Working

* How is the graph constructed?
* Why are there multiple layers?
* What is the entry point?
* How does traversal happen?
* How are neighbors selected?

### Parameters

* M
* efConstruction
* efSearch

Understand:

* Purpose
* Trade-offs
* Effect on accuracy
* Effect on latency
* Effect on memory

### Complexity

* Time Complexity
* Space Complexity
* Index Build Complexity
* Search Complexity

### Production

* Why do Pinecone, Qdrant, Weaviate, Milvus, and FAISS use HNSW?
* When should HNSW not be used?
* Common production tuning strategies.

### Interview Questions

Collect:

* Beginner
* Intermediate
* Senior
* Principal Engineer

### References

Official Documentation

Research Paper

Engineering Blogs

GitHub Implementations
