---
title: "When individual relevance is not enough"
number: 30
gallery: "research"
medium: "Foundational Note"
date: "2026-12-04"
summary: "Ranking documents by their probability of usefulness has a long history. Robertson explains the assumptions that justify it and where considering documents independently breaks down, raising a useful question for agents: what does each new span add to the evidence already selected?"
tags: ["information-retrieval", "ranking", "foundations"]
connections: []
featured: false
draft: false
---

Source: [The Probability Ranking Principle in IR](https://www.staff.city.ac.uk/~sbrp622/papers/ProbabilityRankingPrinciple.pdf) — S. E. Robertson.

## Brief

Robertson examines the probability ranking principle and the assumptions under which it yields an optimal ranking. The paper also examines counterexamples to treating every document independently. Read the statement of the principle, discussion of dependencies, and appendix.

## Why it matters

My inference: two near-identical error spans may each look useful while providing little more information together. An error span and a deployment event may form a better evidence set. Evaluation should therefore inspect the selected collection as well as individual relevance scores.

## A design question

Compare evidence sets containing redundant symptoms, complementary causes, and plausible distractors. Hold the token budget fixed. Does the ranking with better per-item relevance also give the agent enough evidence to reach and support the correct diagnosis?

## Evidence and caveat

Foundational theoretical analysis, not an agent benchmark. The relevance definition, objective, and information available to the system determine when its conclusions apply. The trace-search experiment proposed here is an application of the argument, not a result reported in the paper.
