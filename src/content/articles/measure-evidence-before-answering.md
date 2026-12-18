---
title: "Measure what survives before the agent answers"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-18"
summary: "A summary can help an agent answer while losing the evidence needed to audit that answer. This benchmark measures retained evidence separately from answer quality at similar compression budgets. My takeaway is to test trace summaries directly for missing facts and invented identifiers, then test what the agent can do with them."
tags: ["context-compression", "trace-summaries", "evaluation"]
connections: []
featured: false
draft: false
---

Source: [Testing Context Compression for Long AI Agent Runs: An Evidence-Retention Benchmark](https://arxiv.org/abs/2612.22551) — Anton Sokolov.

## Brief

Sokolov compares compression methods at matched savings and scores retained evidence before the answering step. Results vary with the form and location of evidence; model-written summaries also introduced identifiers absent from the source.

## Why it matters

My application: an indexed trace summary needs a direct evidence-retention test. A correct downstream diagnosis alone cannot show that span identifiers, exceptions, or causal ordering survived.

## A design question

Annotate required facts in a small set of real traces. Compare structured extraction and prose summaries at equal token budgets, measuring missing facts, invented identifiers, and downstream diagnostic accuracy separately.

## Evidence and caveat

A recent preprint with released artifacts, but only nine cases in the first batch and seventeen in the second. Lexical retention misses paraphrases; the answering setup is one-turn use of compressed material, not an entire long-running investigation.
