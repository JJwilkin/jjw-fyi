---
title: "Expensive filters need a query plan"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-19"
summary: "A database paper from 1993 explains why an expensive filter should not always run first. The same question matters when a filter calls a language model: where can it eliminate useful work without processing unnecessary rows?"
tags: ["query-optimization", "foundations", "semantic-filtering"]
connections: []
featured: false
draft: false
---

Source: [Predicate Migration: Optimizing Queries with Expensive Predicates](https://15721.courses.cs.cmu.edu/spring2019/papers/23-optimizer2/hellerstein-sigmod1993.pdf) — Joseph M. Hellerstein; Michael Stonebraker.

## Brief

Hellerstein and Stonebraker model predicate cost alongside selectivity. Their POSTGRES work shows why moving an expensive predicate after a selective join can beat applying every filter as early as possible.

## Why it matters

My connection to semantic trace search: model calls behave like expensive predicates. Use exact service, time, and status conditions where appropriate, then measure whether semantic classification belongs before or after joins that change the candidate set.

## A design question

Benchmark both legal placements of a semantic filter around a selective trace-to-deployment join. Compare the complete result set, model calls, and elapsed time; preserve tenant authorization boundaries in every plan.

## Evidence and caveat

This is foundational SIGMOD research with an implementation and experiments, not evidence about modern LLM accuracy. Its cost assumptions do not make prompt rewrites or approximate classifiers meaning-preserving; validate those separately.
