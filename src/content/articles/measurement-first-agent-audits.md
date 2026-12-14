---
title: "Audit the scorer before explaining the score"
number: 28
gallery: "research"
medium: "Workshop paper"
date: "2026-12-13"
summary: "A benchmark can be vulnerable without proving that an agent used leaked answers. This audit separates those claims, builds comparable control tasks, and checks the scorer against human labels. Its main lesson for us is to validate our measurement before explaining why one retrieval system appears better."
tags: ["agent-evaluation", "benchmarking", "judge-validation"]
connections: []
featured: false
draft: false
---

Source: [Measurement-First Auditing of Agentic Leaderboards: Contamination Susceptibility, Matched-Control Re-evaluation, and Scorer Validation](https://arxiv.org/abs/2610.05830) — Dishu Yang and colleagues.

## Brief

Yang and colleagues separate training exposure, retrieval access, and leaks from the evaluation setup. Their matched-control coding study finds a positive primary accuracy gap whose uncertainty intervals include zero. A separate reproduction scorer fails its validation gate, limiting what its outputs can establish.

## Why it matters

My inference for semantic trace search: a score gap could reflect easier incidents, duplicated issue families, or a weak judge. Match comparison cases by service and failure type, and verify the judge on independently labeled examples before attributing gains to an embedding or planner.

## A design question

Give two blinded reviewers the same retrieved trace bundles. Compare their complete judgments with the automated scorer, including missed relevant evidence and false positives. Would the preferred retrieval configuration change after correcting scorer errors?

## Evidence and caveat

Medium-high methodological value, with explicit controls and uncertainty. The study covers two models and a narrow coding sample; public controls are not proven unexposed. Inconclusive intervals do not establish no effect, and susceptibility does not establish contamination. Read Sections 3, 4.3, 4.5, and limitations, about eight minutes.
