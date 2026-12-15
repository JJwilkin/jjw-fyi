---
title: "Measure whether search finds every required tool"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-15"
summary: "Finding several relevant tools can still leave an agent unable to finish. This study compares retrieval structures using completeness: whether every required tool is returned within the search budget. My takeaway for observability is to test the entire chain, including service lookup and other prerequisites, and measure the time spent discovering it."
tags: ["tool-retrieval", "agent-evaluation", "query-planning"]
connections: []
featured: false
draft: false
---

Source: [Completeness and Cost of Retrieval Structures for Multi-Tool Requests in LLM Agents](https://arxiv.org/abs/2610.41905) — Shuyang Zhang.

## Brief

Zhang compares six retrieval structures on AppWorld and MCP-Bench. The study measures complete tool sets alongside retrieval cost, and finds different failure patterns: missed prerequisites versus needed tools ranked below the cutoff.

## Why it matters

My application: a trace investigation may need a service resolver before a span query can run. Counting individually relevant tools can hide that broken dependency.

## A design question

Label complete acceptable tool sets for twenty investigations. Report completeness at a fixed budget, task success, latency, and discovery tokens. Separate missing prerequisites from misses that a larger candidate pool could recover.

## Evidence and caveat

Medium evidence: a preprint with two testbeds and a downstream check. Results depend on one navigating LLM and base-size embedding models; complete versus incomplete task outcomes are partly observational.
