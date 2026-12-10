---
title: "Understand the graph beneath vector search"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-10"
summary: "HNSW searches a hierarchy of proximity graphs, moving from coarse navigation to a broader local search. Its design helps explain why removing navigation paths or narrowing search effort can hurt recall."
tags: ["foundations", "vector-indexes", "graph-search"]
connections: []
featured: false
draft: false
---

Source: [Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs](https://arxiv.org/abs/1603.09320) — Yu. A. Malkov and colleagues.

## Brief

Malkov and Yashunin combine randomized graph layers with neighbor-selection heuristics that preserve useful connections between clusters. Query-time search breadth controls the tradeoff between work and nearest-neighbor recall.

## Why it matters

This gives a concrete model for the index beneath semantic trace search. My inference is that matching the right embedding is only part of retrieval: the search must still reach that vector within its traversal budget.

## A design question

Hold embeddings fixed and vary search breadth and filter restrictiveness. Compare results with exact eligible nearest neighbors before attributing misses to the embedding model.

## Evidence and caveat

The work first appeared in 2016; the linked manuscript was revised in 2018. It establishes a foundational index design, not an authorization protocol or proof that nearest neighbors are useful diagnostic evidence. Read sections 3–4, about eight minutes.
