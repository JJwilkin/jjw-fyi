---
title: "Decide what good means before running the evaluation"
number: 29
gallery: "research"
medium: "Engineering article"
date: "2026-12-13"
summary: "Anthropic describes how to design evaluations around the behavior you actually care about. The practical ideas include checking graders against humans, choosing metrics before seeing results, and reporting uncertainty. For our search system, exact filters and useful evidence need separate checks before measuring the final investigation outcome."
tags: ["evaluation", "experimental-design", "llm-judges"]
connections: []
featured: false
draft: false
---

Source: [Building strong safety evaluations](https://www.anthropic.com/research/building-strong-safety-evaluations) — Anthropic.

## Brief

Anthropic recommends matching the experiment to its question, validating graders against human labels, and writing the analysis plan before inspecting results. It also describes paired comparisons and reporting uncertainty rather than relying on a headline average.

## Why it matters

My proposed application: test tenant, time, and identifier constraints with exact expected results. Separately judge whether semantic retrieval supplies useful incident evidence. Then measure whether the agent reaches a supported diagnosis within its tool and latency budget. These answer different questions.

## A design question

Before comparing two rerankers, freeze the query set, relevance rubric, primary metric, and acceptable constraint violations. Run both on identical corpus snapshots. Does the decision hold when reviewers audit a blinded sample of the results?

## Evidence and caveat

Medium evidence: specific engineering guidance from a model vendor, written for safety evaluations rather than observability retrieval. The proposed three-layer evaluation is our adaptation, not a reported result. Read grader calibration, preregistration, and reporting sections, about six minutes.
