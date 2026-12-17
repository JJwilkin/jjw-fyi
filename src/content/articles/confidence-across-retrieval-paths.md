---
title: "Test confidence across alternative search paths"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-17"
summary: "An agent can repeat the same answer because it keeps finding the same evidence. This study changes intermediate search and reasoning steps, then measures agreement with the original answer. My takeaway is to test confidence across alternative search paths and compare the extra cost with the errors this catches."
tags: ["agentic-search", "uncertainty", "evaluation"]
connections: []
featured: false
draft: false
---

Source: [Uncertainty Quantification for Retrieval-Augmented Reasoning](https://arxiv.org/abs/2510.11483) — Heydar Soudani; Hamed Zamani; Faegheh Hasibi.

## Brief

Soudani and colleagues propose R-squared-C: perturb intermediate steps through query paraphrasing, critical rethinking, or answer validation, then score agreement with the original response. Their QA experiments evaluate error discrimination, abstention, and model selection.

## Why it matters

My application: record which evidence and query changes lead to a different diagnosis. This could help distinguish a fragile investigation from one that survives reasonable changes in the search path.

## A design question

On labeled incidents, compare repeated final-answer sampling with intermediate-query perturbation at the same token and tool-call budget. Measure incorrect diagnoses accepted, useful answers retained, and latency.

## Evidence and caveat

The SIGIR 2026 work evaluates QA systems, not production incident response. Agreement can preserve a shared mistake, and a score that ranks errors well is not automatically a calibrated probability. The linked preprint predates the conference version.
