---
title: "When search finds the benchmark answer"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-13"
summary: "An agent can score well because search found the answer key. This study separates benchmark metadata, question context, and explicit answer leakage. For an observability agent, the useful experiment is to replay incidents with and without access to the final postmortem, while keeping the raw evidence fixed."
tags: ["agentic-search", "evaluation", "data-leakage"]
connections: []
featured: false
draft: false
---

Source: [Search-Time Contamination in Deep Research Agents: Measuring Performance Inflation in Public Benchmark Evaluation](https://arxiv.org/abs/2606.05241) — Yongjie Wang and colleagues.

## Brief

Wang and colleagues inspect search-enabled agents on medical benchmarks. Their taxonomy distinguishes finding benchmark metadata, finding question context, and finding an explicit answer. The last category has the clearest association with correct predictions; a benchmark URL alone does not prove an advantage.

## Why it matters

My application to incident investigation: a postmortem may be valuable production knowledge but an answer key in a benchmark meant to test diagnosis from raw telemetry. Define which ability each evaluation measures before deciding what retrieval may access.

## A design question

Replay the same incidents against two corpus snapshots: raw traces plus pre-incident documentation, and that corpus plus final postmortems. Log retrieved chunks and their timestamps. Does a new retrieval strategy still improve diagnosis in the first condition?

## Evidence and caveat

Medium evidence: a preprint with observable trajectories and statistical analysis, concentrated on medical tasks. Associations after leakage are not a clean randomized causal estimate. URL rules and automated detection can miss contamination. Selected reading: taxonomy, Sections 5.2–5.4, and limitations, about eight minutes.
