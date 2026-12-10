---
title: "Choose search after estimating the filter"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-10"
summary: "Metadata filters change how vector search behaves. FAVOR estimates how much data matches, then chooses between scanning the filtered data and navigating a graph."
tags: ["filtered-search", "query-planning", "retrieval-evaluation"]
connections: []
featured: false
draft: false
---

Source: [FAVOR: Efficient Filter-Agnostic Vector ANNS Based on Selectivity-Aware Exclusion Distances](https://arxiv.org/abs/2605.07770) — Junjie Song and colleagues.

## Brief

FAVOR routes restrictive filters to a pre-filtered exact scan. For other queries, it modifies graph traversal distances to favor matching vectors while retaining nonmatching nodes as useful navigation steps.

## Why it matters

My inference for trace search is that a narrow tenant, service, and time filter can make exact scanning competitive. The best execution plan depends on the remaining data, not only the embedding index.

## A design question

Measure recall and latency against an exact filtered baseline while varying the matching fraction and its correlation with vector similarity. Where does scanning become cheaper on real telemetry?

## Evidence and caveat

The preprint evaluates several datasets and filter types, but assigns metadata randomly and measures single-threaded performance with SIMD disabled. Its switching threshold is workload-specific, not a production default. Read sections 3–4 and 6.1–6.2, about eight minutes.
