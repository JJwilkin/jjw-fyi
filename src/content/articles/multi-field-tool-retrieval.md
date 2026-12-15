---
title: "Search tools by purpose, inputs, and outputs"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-15"
summary: "A tool can sound useful while requiring an input the agent does not have. Multi-Field Tool Retrieval separates purpose, parameters, output, and examples when ranking tools. For an observability agent, I would test whether this helps distinguish raw span search from aggregation, while keeping execution checks tied to the original tool contract."
tags: ["tool-retrieval", "semantic-search", "query-rewriting"]
connections: []
featured: false
draft: false
---

Source: [Multi-Field Tool Retrieval](https://aclanthology.org/2026.emnlp-main.2212/) — Yichen Tang and colleagues.

## Brief

Tang and colleagues align queries with four tool fields and learn how to combine their scores. A missing-parameter penalty lowers the rank of poorly matched tools.

## Why it matters

My application: index the difference between returning individual spans and returning an aggregate. Both may match a latency question, but only one may produce the evidence needed for the next step.

## A design question

Compare whole-description retrieval with field-based retrieval on paired tasks that change the available IDs or required output. Measure successful execution as well as ranking quality. Enforce tenant and permission constraints separately.

## Evidence and caveat

Medium-high evidence: EMNLP experiments across five datasets and a mixed collection. Generated fields can hallucinate; the paper evaluates retrieval, not downstream execution, and recommends original documentation for calls.
