---
title: "Test one assessment pass first"
number: 28
gallery: "research"
medium: "Research Note"
date: "2026-12-04"
summary: "A controlled study finds that one assessment pass captures the gains of document selection in its question-answering tests. For an observability agent, compare a simple scorer with repeated judges using the same evidence pool and context budget before paying for extra calls."
tags: ["reranking", "retrieval-evaluation", "context-engineering"]
connections: []
featured: false
draft: false
---

Source: [A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation](https://arxiv.org/abs/2611.37839) — Jungseob Lee and colleagues.

## Brief

Lee and colleagues hold questions, candidate pools, answer generation, and context size fixed while changing assessment recipes. Across their main benchmarks, extra judgments, roles, and answer votes add no reliable gain beyond one pass. Cross-encoders are also competitive. Read sections 3, 5.2, 5.3, 5.5, and Limitations.

## Why it matters

My inference: an elaborate evidence-review stage can look better simply because it receives different candidates or more context. Keeping those inputs fixed makes it possible to test whether additional assessment actually improves an incident investigation.

## A design question

On the same incident cases, compare unfiltered retrieval, one cross-encoder or LLM scoring pass, and repeated assessments. Keep the candidate pool and context budget fixed. Measure correct diagnoses alongside tokens and latency. Repeat complete benchmark runs to estimate uncertainty separately.

## Evidence and caveat

Controlled recent preprint, limited to English short-answer QA and fixed pools of at most 20 passages. It does not test complete agents that debate or retrieve iteratively. Call counts are not latency measurements, and the same checkpoint assesses and answers in the comparisons.
