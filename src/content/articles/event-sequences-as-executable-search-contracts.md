---
title: "Event sequences as executable search contracts"
number: 29
gallery: "research"
medium: "Technical documentation"
date: "2026-11-30"
summary: "Elastic’s event query language makes order, shared identifiers, and time windows explicit. It also supports missing events and sequence expiration. These are useful building blocks for testing a request such as finding retries after a failure on the same request, without treating similar wording as sufficient evidence."
tags: ["structured-retrieval", "query-planning", "observability"]
connections: []
featured: false
draft: false
---

Source: [EQL syntax reference](https://www.elastic.co/docs/reference/query-languages/eql/eql-syntax) — Elastic.

## Brief

EQL sequences match events in chronological order. The by clause joins shared values, maxspan bounds elapsed time from the first event, and until expires an unfinished sequence. Missing-event clauses require a time bound. Read Sequences through the until examples.

## Why it matters

My inference: a semantic retriever could identify promising event descriptions, while an explicit sequence query checks the structural constraints. Evaluate both stages rather than asking one relevance score to represent all requirements.

## A design question

For failure-then-retry searches, include the wrong request ID, reversed order, an expired sequence, and a missing success event. Assert the complete matching sequences. Separately test whether missing telemetry is being mistaken for evidence that an event never occurred.

## Evidence and caveat

Authoritative implementation documentation, not a retrieval-quality benchmark. Its process-ID reuse example shows why a shared identifier alone can produce false matches. Mapping these operators to LLM spans and deciding how to handle incomplete capture remain design work.
