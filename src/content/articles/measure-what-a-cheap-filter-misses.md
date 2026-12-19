---
title: "Measure what a cheap filter misses"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-19"
summary: "A cheap model can save calls to a stronger model, but fewer calls do not prove a better search system. This study separates weak proxy models from poor decision thresholds and counts the cost of setting up the cascade."
tags: ["semantic-filtering", "evaluation", "model-cascades"]
connections: []
featured: false
draft: false
---

Source: [Cascadeability and the Realization Gap: An Empirical Study of LLM-Powered Semantic Filtering](https://arxiv.org/abs/2611.23898) — Nan Hou; Kangfei Zhao; Jiadong Xie; Jeffrey Xu Yu.

## Brief

Hou and colleagues compare four semantic-filter systems on ten workloads. Their retrospective diagnostic separates the savings that fixed proxy scores could support from the savings a system actually achieves, while checking accuracy.

## Why it matters

My application to trace search: failure spans may be a tiny minority. A filter that rejects almost everything can look efficient while losing the incidents you need. Measure positive-class recall and end-to-end costs, including proxy scoring and calibration.

## A design question

Label a manageable trace sample, retain every proxy score, and compare achieved recall and savings with the best thresholds on that sample. Use a separate holdout to decide whether the deployed thresholds are safe enough.

## Evidence and caveat

The study releases code and data, but examines single predicates over static collections. Its reference labels come from LLMs, and the retrospective best threshold is a diagnostic requiring complete labels, not a free online guarantee.
