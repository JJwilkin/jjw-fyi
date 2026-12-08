---
title: "Measure errors associated with retrieved noise"
number: 29
gallery: "research"
medium: "Technical documentation"
date: "2026-12-07"
summary: "Ragas offers a metric for incorrect answer claims supported by retrieved material. It is a useful diagnostic, provided the reference answer is complete enough to judge those claims."
tags: ["retrieval-evaluation", "noise-sensitivity", "llm-judges"]
connections: []
featured: false
draft: false
---

Source: [Noise Sensitivity](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/noise_sensitivity/) — Ragas.

## Brief

Noise Sensitivity decomposes an answer into claims and checks context support and reference correctness. Relevant and irrelevant modes inspect different retrieved-context groups; lower scores are better.

## Why it matters

Similar-looking spans can supply plausible but wrong details. This metric offers a way to inspect that failure beyond asking whether the retrieved text sounds relevant.

## A design question

Keep correct incident evidence fixed, add a plausible unrelated span, and compare answers and claim-level judgments. Record the added span and inspect any changed diagnosis manually.

## Evidence and caveat

These are undated implementation docs, not independent benchmark evidence. Judgments depend on the model and reference answer: missing reference details can make valid extra claims appear wrong. Context support alone does not prove that noise caused a claim. Read the example and calculation explanation, about five minutes.
