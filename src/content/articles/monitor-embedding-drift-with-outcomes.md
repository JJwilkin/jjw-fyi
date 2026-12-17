---
title: "Use embedding drift to choose what to re-evaluate"
number: 29
gallery: "research"
medium: "Technical article"
date: "2026-12-17"
summary: "Evidently compares five ways to detect changes in text embeddings, with notebooks that reproduce the experiments. A classifier trained to distinguish old data from new data is their recommended starting point. My application is to use drift to trigger targeted retrieval evaluation, then check whether quality actually changed."
tags: ["embeddings", "data-drift", "observability"]
connections: []
featured: false
draft: false
---

Source: [Shift happens: we compared 5 methods to detect drift in ML embeddings](https://www.evidentlyai.com/blog/embedding-drift-detection) — Evidently AI.

## Brief

Evidently compares five drift detectors using artificial class-balance shifts on three text datasets and two embedding models. Its experiments favor a domain classifier as a practical default and show that detector behavior depends on representation and dimensionality reduction.

## Why it matters

My application: compare incoming investigation queries and trace summaries with a known baseline. A drift alert can identify services or query types that need fresh relevance judgments.

## A design question

Introduce a new error family, a tenant-mix change, and an embedding-model upgrade separately. Compare drift alerts with labeled retrieval quality and false-alarm rates; do not treat every shift as a regression.

## Evidence and caveat

A reproducible vendor engineering study, first published in 2023 and updated in 2025. The artificial class-balance shifts do not cover every production change, and drift alone does not establish degraded task performance.
