---
title: "Optimize the whole semantic query"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-19"
summary: "An agent can improve a semantic query by inspecting intermediate results and trying changes across the whole plan. For trace search, the useful lesson is to measure missed evidence alongside latency and cost."
tags: ["query-planning", "semantic-search", "agent-evaluation"]
connections: []
featured: false
draft: false
---

Source: [Agent-Driven Optimization for Semantic Query Plans](https://arxiv.org/abs/2612.26961) — Joy Ren; Matthew Russo; Michael Cafarella; Tim Kraska; Samuel Madden.

## Brief

Ren and colleagues introduce RAPTOR, an agent that explores data, rewrites query plans, and inspects operator-level results. Its search can change several parts of a plan together, rather than tuning each step independently.

## Why it matters

My application to observability: a cheap early filter may discard the spans needed by every later step. Record row counts, evidence losses, model costs, and latency at each boundary so a planner can locate that mistake.

## A design question

On held-out incidents, compare a fixed structured-filter-plus-semantic-filter plan with an agent-proposed plan. Charge both the planning work and execution, and require the same incident-evidence recall before accepting savings.

## Evidence and caveat

The preprint includes benchmark comparisons and an artifact link, but does not establish gains on production traces. Some quality signals use model-generated reference labels; those are not independent human ground truth. Keep evaluation incidents separate from optimization examples.
