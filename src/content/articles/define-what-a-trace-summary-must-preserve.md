---
title: "Define what the summary must preserve"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-18"
summary: "What makes a short summary useful depends on what it must help predict. The information bottleneck method formalizes a tradeoff between compression and information about a target. My design implication is to define the questions a trace summary should support before choosing its fields, and keep raw evidence for questions that fall outside that target."
tags: ["information-bottleneck", "representation", "context-engineering"]
connections: []
featured: false
draft: false
---

Source: [The information bottleneck method](https://arxiv.org/abs/physics/0004057) — Naftali Tishby; Fernando C. Pereira; William Bialek.

## Brief

Tishby, Pereira, and Bialek formulate compression that preserves information about a target variable. Their framework makes relevance depend on the relationship between the source and the task, rather than on compactness alone.

## Why it matters

My application: a summary designed for latency diagnosis may omit information needed for answer-quality review or access-control auditing. Define those uses explicitly before treating one summary as sufficient for every search.

## A design question

Compare one generic summary with task-specific summaries at the same storage budget. Evaluate latency, answer-quality, and authorization questions separately, including questions not used when designing the summary.

## Evidence and caveat

Foundational 1999 theory, posted to arXiv in April 2000. It does not supply a ready-made LLM summarizer or guarantee preservation for unknown future questions; target choice and distribution assumptions matter.
