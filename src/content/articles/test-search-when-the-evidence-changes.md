---
title: "Test search when the evidence changes"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-07"
summary: "A search benchmark should change its evidence as well as its questions. This paper tests whether answers stay stable, change, or abstain when the underlying documents change."
tags: ["retrieval-evaluation", "metamorphic-testing", "rag"]
connections: []
featured: false
draft: false
---

Source: [When Knowledge Changes: Metamorphic Testing of RAG Systems with Mutations](https://arxiv.org/abs/2607.26843) — Jinhan Kim and colleagues.

## Brief

Kim and colleagues mutate documents before indexing to test the full retrieval and answer pipeline. They also mutate retrieved context separately, helping distinguish retrieval failures from answer-generation failures.

## Why it matters

For an observability agent, my inference is that changing a span's formatting should differ from changing its authoritative outcome. Each transformation needs an explicit expected answer behavior.

## A design question

At a fixed telemetry snapshot, compare harmless formatting changes with removal of the only supporting span. Does the agent preserve its answer in the first case and acknowledge missing evidence in the second?

## Evidence and caveat

The study covers five datasets and one RAG architecture. Baseline answers are screened for correctness, which partly couples preservation checks to ground-truth agreement; its headline comparison with RAGAS is not general proof of superiority. Read sections 4, 5.2, and 8, about nine minutes.
