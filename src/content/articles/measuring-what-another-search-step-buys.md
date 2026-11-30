---
title: "Measuring what another search step buys"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-11-30"
summary: "When an agent beats one-shot retrieval, the gain may come from searching again rather than choosing better actions. This paper compares a single search, a fixed search loop, and a full agent. For incident investigation, test whether missing evidence needs a rewritten query or navigation through a trace relationship."
tags: ["agentic-search", "retrieval-evaluation", "query-planning"]
connections: []
featured: false
draft: false
---

Source: [What Agent Benchmarks Don’t Tell You: Recoverability and Credit Assignment in Agentic Retrieval Evaluation](https://aclanthology.org/2026.realm-1.47/) — Sai Krishna Rallabandi and colleagues.

## Brief

Rallabandi and colleagues organize evaluation around recoverability: whether initially missed evidence remains reachable. A fixed iterative loop captures much of the apparent agent gain on reformulation-friendly corpora. Structural navigation leaves a stronger role for agency in their longest-horizon setting. Read the evaluation protocol, ablation ladder, and limitations.

## Why it matters

My inference: benchmark an incident agent against both one-shot retrieval and a simple repeated-search baseline. Otherwise, extra retrieval effort may be mistaken for better planning.

## A design question

Create separate cases where a missed span is recoverable by paraphrasing, by following a parent or linked trace, or not recoverable from the available data. Compare complete evidence sets, diagnosis accuracy, search calls, and latency across all three systems.

## Evidence and caveat

A workshop study with multiple corpora and reader models, but the navigation claim rests on one corpus. Not every corpus has all three comparison arms, and cross-corpus cost accounting uses search calls rather than uniform token and latency measurements.
