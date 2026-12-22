---
title: "Test current and historical memory separately"
number: 29
gallery: "research"
medium: "Implementation guide"
date: "2026-12-22"
summary: "This small repository compares flat memory, latest-only memory, and memory that preserves valid-time versions. Its useful lesson is to test current facts and historical questions separately before introducing a larger memory system."
tags: ["temporal-retrieval", "implementation", "benchmarks"]
connections: []
featured: false
draft: false
---

Source: [temporal-recall](https://github.com/Keyan-sm/temporal-recall) — Keyan-sm.

## Brief

The repository supplies an offline exact-match benchmark and a lightweight versioned store. All policies share a retriever, isolating how they select facts for current versus historical queries.

## Why it matters

My application to observability: service ownership now and ownership during last week's outage are different queries. Preserve enough version history to evaluate both, and include the incident time in retrieval requests.

## A design question

Build a small fixture with three ownership changes. Assert complete answers for current and as-of queries, then add a late correction to identify what the valid-time-only benchmark does not test.

## Evidence and caveat

This is runnable implementation documentation, checked December 22, 2026; no publication date is asserted. The benchmark makes retrieval easy and tests valid time, not full bitemporal correction behavior, despite the policy name. Reported scores are author measurements, not an independent audit.
