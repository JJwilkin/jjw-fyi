---
title: "The old indexing problem behind modern telemetry search"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-14"
summary: "The original LSM-tree paper starts with a familiar problem: cheaply indexing a growing history of activity. It batches movement from memory to disk while searches cover both components. The useful lesson for an agent's data layer is to distinguish deferred storage maintenance from whether recent evidence can be queried."
tags: ["storage-engines", "indexing", "telemetry-storage"]
connections: []
featured: false
draft: false
---

Source: [The Log-Structured Merge-Tree (LSM-Tree)](https://www.cs.umb.edu/~poneil/lsmtree.pdf) — Patrick O'Neil and colleagues.

## Brief

O'Neil and colleagues reduce indexing work by accumulating changes in memory and moving them into disk components through merges. Queries search both memory and disk. The paper explicitly frames its use case around activity histories and logs.

## Why it matters

My connection: a telemetry system can postpone expensive consolidation without inherently hiding recent records. That is a useful reference point when deciding whether a semantic index should offer a fresh-data scan alongside its optimized historical index.

## A design question

Compare searching an optimized historical index alone with searching it plus a small recent-data buffer. Measure extra query cost, duplicate handling, and recall for the newest spans. Define exactly when a record moves between the two paths.

## Evidence and caveat

High foundational evidence, with analysis tied to 1990s disks and ordered indexes. Its cost numbers do not predict modern vector-search performance, and an LSM-tree is not an approximate nearest-neighbor algorithm. Read the introduction and the two-component design in Section 2, about eight minutes.
