---
title: "Retrieve event patterns, then inspect occurrences"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-24"
summary: "ATLAS searches reusable log templates and adapts retrieval to the query type. For an observability agent, this suggests finding relevant event patterns first, then inspecting the actual occurrences. Test template ranking and incident evidence separately, because the right pattern does not guarantee the right event."
tags: ["semantic-search", "log-templates", "reranking", "retrieval-evaluation"]
connections: []
featured: false
draft: false
---

Source: [ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis](https://arxiv.org/abs/2612.14245) — Sayantan Pal et al.

## Brief

ATLAS indexes log templates and combines query reformulation, dense retrieval, lexical reranking, and a contrastively trained encoder. Its TEMPLAR benchmark distinguishes raw log-line queries from natural-language questions, with event-level splits for the trained encoder.

## Why it matters

My inference: use templates to discover event families, then retrieve their occurrences with tenant, service, time, and trace constraints. This keeps semantic discovery connected to concrete evidence.

## A design question

Does template-first retrieval find the decisive occurrence faster than raw-span search at the same latency budget? Score both stages separately.

## Evidence and caveat

The paper reports AAAI-IAAI 2027 acceptance. Public queries and variants include synthetic generation; template-ranking scores do not establish root-cause accuracy. Template abstraction also needs a separate path for diagnostically important parameter values.
