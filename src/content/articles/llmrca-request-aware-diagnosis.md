---
title: "Compare slow requests with the right baseline"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-16"
summary: "A long model response can be slow without being broken. LLMRCA combines metrics, logs, and traces, and uses token counts to account for expected request duration. My takeaway for an observability agent is to preserve workload context alongside anomalies, then test performance failures separately from wrong answers that never raise an exception."
tags: ["root-cause-analysis", "llm-observability", "multimodal-telemetry"]
connections: []
featured: false
draft: false
---

Source: [LLMRCA: Multilevel Root Cause Analysis for LLM Applications Using Multimodal Observability Data](https://doi.org/10.1145/3806200) — Gou Tan and colleagues.

## Brief

Tan and colleagues build a graph from multiple telemetry signals, detect unusual reconstruction errors, and apply structural verification rules. Request categories derived from token-based duration estimates help account for naturally variable latency.

## Why it matters

My application: a searchable incident summary should retain input and output token counts, model configuration, and links to the underlying evidence. Otherwise, a large healthy request can look like a useful example of a latency fault.

## A design question

Create matched healthy and faulty requests across token-length ranges. Compare false alarms with and without workload context, then score component localization and answer-quality diagnosis separately.

## Evidence and caveat

Medium-high evidence: a journal study with ablations, evaluated on one RAG application. Its quality indicators do not establish factual or reasoning correctness, and converting signals to time series can discard information.
