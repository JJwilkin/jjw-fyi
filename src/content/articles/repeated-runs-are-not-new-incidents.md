---
title: "Repeated runs are not new incidents"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-02"
summary: "Running one incident a hundred times does not provide the same evidence as testing a hundred different incidents. This paper separates variation between tasks from variation between repeated executions, helping explain when a benchmark improvement is more precise than the evidence warrants."
tags: ["agent-evaluation", "reliability", "statistics"]
connections: []
featured: false
draft: false
---

Source: [A Hierarchical Statistical Framework for Evaluating Agent Reliability](https://arxiv.org/abs/2611.19614) — Mirco Milletarì and colleagues.

## Brief

Milletarì and Kundu organize evaluation by scenarios, tasks, and repeated executions. Their uncertainty analysis distinguishes execution noise from differences in task difficulty. It also separates single-attempt success, success with retries, and consistent success. Read the modeling assumptions and section 3.2, especially the numerical example.

## Why it matters

My inference: a trace-search benchmark should preserve incident IDs when aggregating results. Otherwise, many repeats of a small incident set can make confidence intervals appear too narrow for claims about future incidents.

## A design question

Compare two uncertainty estimates for the same experiment: one preserving incident groups and one flattening every run. Keep paired old-versus-new results per incident, and report individual regressions alongside the average change.

## Evidence and caveat

A recent statistical preprint with derivations and a benchmark case study. The analysis assumes independent runs conditional on each task and independently sampled tasks. Shared mutable memory or correlated incident families require additional treatment. More repeats improve fixed-benchmark precision without eliminating uncertainty about unseen tasks.
