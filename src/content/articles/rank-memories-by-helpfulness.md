---
title: "Rank memories by how much they help"
number: 27
gallery: "research"
medium: "Research Note"
date: "2026-12-04"
summary: "A memory can matter even when it sounds unlike the question. Jetriever scores every stored memory for usefulness, suggesting that trace-search tests should include evidence connected through system knowledge and measure what the first retrieval stage misses."
tags: ["agent-memory", "retrieval", "utility-ranking"]
connections: []
featured: false
draft: false
---

Source: [Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478) — Ruizhe Li and colleagues.

## Brief

Li and colleagues replace similarity retrieval with a decision model that scores every memory for usefulness to the answer. Their November 18 revision reports strong results on indirect memory queries, including 84.8 percent rank-one recall on 125 InMind tasks. Read sections 2, 4, 5.3, and 6.2.

## Why it matters

My inference: a deployment record may help explain a timeout even when its wording differs from the error. A benchmark should label evidence that changes the diagnosis, and separately measure whether candidate retrieval finds it and whether ranking places it inside the context budget.

## A design question

Build incident questions with useful evidence that shares few words with the symptom. Compare hybrid retrieval, a utility reranker over its candidates, and full-pool scoring on a small authorized corpus. Report candidate recall, final diagnosis accuracy, cost, and tail latency.

## Evidence and caveat

Recent preprint; assessed version 2. The scorer comparison uses 20 questions, and the MemoryAgentBench experiment uses a 60-question sample. Full-pool work grows linearly with stored memories. These results do not establish production-scale trace-search performance or prove that every cheap prefilter is unsuitable.
