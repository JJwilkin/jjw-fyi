---
title: "Repeat the agent and check the judge"
number: 29
gallery: "research"
medium: "Technical documentation"
date: "2026-12-02"
summary: "LangSmith can repeat each test example and show the individual outputs behind an average score. Its experiment settings also rerun evaluators, so a practical reliability test should separate variation in the agent from variation in the scoring process."
tags: ["evaluation", "observability", "tooling"]
connections: []
featured: false
draft: false
---

Source: [How to evaluate with repetitions](https://docs.langchain.com/langsmith/repetition) — LangChain.

## Brief

The repetitions guide shows how to configure repeated runs and inspect individual feedback scores and standard deviations. The companion [experiment configuration guide](https://docs.langchain.com/langsmith/experiment-configuration) states that repetitions rerun both the target and its evaluators. Read these two short sections together.

## Why it matters

My inference: a changing score may reflect a changing investigation, a changing judge, or both. Keeping the original trace available makes those possibilities easier to distinguish.

## A design question

Run the agent repeatedly with deterministic checks for exact evidence IDs. Separately score one frozen trace repeatedly with the LLM judge. Reset mutable agent state and avoid replaying cached model outputs when the goal is to measure fresh execution variability.

## Evidence and caveat

Authoritative implementation documentation rather than a statistical study. A repetition setting and displayed standard deviation do not establish adequate sample size, independent executions, or calibrated confidence intervals.
