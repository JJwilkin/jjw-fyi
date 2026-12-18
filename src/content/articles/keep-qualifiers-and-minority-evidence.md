---
title: "Keep the qualifier and the rare failure"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-18"
summary: "A trace summary can keep the common pattern and lose the exception that explains the incident. KEEP-Bench tests whether compression preserves alternative interpretations, explicit conditions, and minority evidence. I would use these three failure types to build a focused evaluation set for observability summaries."
tags: ["evidence-preservation", "summarization", "retrieval-evaluation"]
connections: []
featured: false
draft: false
---

Source: [KEEP-Bench: Evaluating Evidence Preservation in Context Compression](https://arxiv.org/abs/2610.26827) — Ziqing Man; Di Wu; Jia-Chen Gu; Junyi Zhang; Kai-Wei Chang; Nanyun Peng.

## Brief

Man and colleagues introduce 4,102 controlled cases covering parallel, conditional, and imbalanced evidence. The benchmark evaluates whether required propositions survive compression rather than relying only on a reader's final answer.

## Why it matters

My application: preserve a condition such as an error occurring only after a retry, and a rare failing span among many healthy spans. Both can matter more than the dominant narrative.

## A design question

Create trace pairs differing only in one qualifier or one rare failure. Require the summaries to preserve that difference and retain links to both plausible service identities when names are ambiguous.

## Evidence and caveat

A preprint with code and data. Its controlled RAG-style inputs and model-based judging do not establish performance on production telemetry; validate the rubric against human judgments and real trace structures.
