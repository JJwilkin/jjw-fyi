---
title: "Does the search agent find it again?"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-02"
summary: "A retrieval agent can find the right source once and miss it on the next attempt. This study repeats documentation questions and traces where the runs diverge, suggesting that incident search should measure consistent evidence retrieval as well as answer quality."
tags: ["retrieval-evaluation", "agent-traces", "reliability"]
connections: []
featured: false
draft: false
---

Source: [Agentic Systems Need Multi-Run Evaluation: A Study of Retrieval and Response Variability in a Deployed Enterprise RAG System](https://arxiv.org/abs/2611.31266) — Karan Gupta and colleagues.

## Brief

Gupta and colleagues run 739 questions ten times each. Correct-page retrieval reaches 69.4 percent when any run counts, but 50.9 percent when every run must succeed. They align traces to locate the first differing decision. Read the methods, results, and limitations.

## Why it matters

My inference: an observability agent should be evaluated on whether it repeatedly finds the decisive spans. A convincing answer from one execution does not establish that reliability.

## A design question

Repeat each incident investigation with the same data snapshot. Record retrieved span IDs, search plans, and final diagnoses. Compare per-run evidence coverage and all-run success; inspect the first differing tool action without assuming it caused the final failure.

## Evidence and caveat

A useful deployed-system study, limited to one documentation setting. Correct-page retrieval is an imperfect proxy for correct answers. Its judge lacks independent human validation, and divergence attribution depends on fixed similarity thresholds rather than causal interventions.
