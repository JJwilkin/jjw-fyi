---
title: "Retrieve evidence against the diagnosis too"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-17"
summary: "Finding evidence for a diagnosis is only half the task. This paper builds separate supporting and contradicting evidence sets. Its strongest lesson is that including valid evidence does not guarantee a correct verdict, especially when retrieval or the data distribution changes. I would evaluate evidence coverage and diagnosis accuracy separately."
tags: ["retrieval-evaluation", "conformal-prediction", "evidence"]
connections: []
featured: false
draft: false
---

Source: [Two-Sided Conformal Evidence Sets for Retrieval-Augmented Generation](https://arxiv.org/abs/2611.10335) — Ben Jenkins; Mihaela Cardei.

## Brief

Jenkins and Cardei calibrate separate support and refutation sets. Under exchangeability and with relevant evidence in the candidate pool, the method provides marginal inclusion guarantees. Their experiments distinguish inclusion of evidence from correctness of the final verdict.

## Why it matters

My application: an observability agent should preserve contradictory traces alongside supporting examples, with explicit links from each item to the claim being tested.

## A design question

Build incident cases with support, contradiction, and neither. Report candidate-pool recall, coverage on each side, set size, verdict accuracy, and abstention. Repeat on a held-out service and after a deployment change.

## Evidence and caveat

This is a preprint with labeled-pool experiments and a small live pilot. Distribution shift reduced coverage; the pilot also exposed poor verdict transfer. Calibration cannot recover evidence that retrieval never found.
