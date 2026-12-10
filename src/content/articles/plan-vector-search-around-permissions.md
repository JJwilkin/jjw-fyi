---
title: "Plan vector search around permissions"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-10"
summary: "Permissions can guide the physical layout of a vector index. Veda groups data by role combinations and coordinates searches across indexes to reduce wasted work."
tags: ["access-control", "vector-indexes", "multi-tenancy"]
connections: []
featured: false
draft: false
---

Source: [Don't Be a Pot Stirrer! Authorized Vector Data Retrieval via Access-Aware Indexing](https://arxiv.org/abs/2605.01342) — Shanshan Han and colleagues.

## Brief

Veda and EffVeda trade limited duplication for cheaper searches over authorized data. They search authorized-only indexes first, then use the current result distances to guide exploration of mixed indexes while checking candidate permissions.

## Why it matters

For an observability agent, my inference is that access enforcement and authorized-result recall need separate measurements. A search can return no forbidden traces yet still miss the most useful allowed ones.

## A design question

Compare one shared index with role-aware partitions at equal memory budgets. Measure authorized recall, latency, and complete expected results after permission changes, including immediate revocations.

## Evidence and caveat

The preprint tests three datasets with generated permission workloads. Its main construction assumes static data and policies; dynamic updates are sketched in an appendix. Approximate-search quality assumptions do not establish production revocation consistency. Read sections 2, 6, 7.1, and appendix I, about eight minutes.
