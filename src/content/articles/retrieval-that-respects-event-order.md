---
title: "Retrieval that respects event order"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-11-30"
summary: "A search result can mention all the right events and still tell the wrong story. This paper tests whether retrieval models preserve event order. For trace search, try keeping the vocabulary fixed while reversing whether a deployment happened before or after a failure."
tags: ["semantic-search", "retrieval-evaluation", "temporal-reasoning"]
connections: []
featured: false
draft: false
---

Source: [Do Retrieval Ranking Models Capture Event Order? A Study of Timeline-Constrained Retrieval](https://arxiv.org/abs/2611.04343) — Alon Eirew and colleagues.

## Brief

Eirew and colleagues separate support for individual events from support for their order. On disaster reports, their order-preserving alignment method outperforms semantic retrievers and rerankers. Read the relevance definition, alignment comparison, and limitations.

## Why it matters

My inference: an observability search should distinguish a timeout after a deployment from the same timeout before it. Topic similarity alone cannot establish that distinction, and correct order still does not establish causation.

## A design question

Build paired traces with identical event descriptions but reversed timestamps. Does the ranking change appropriately? Score semantic relevance and temporal correctness separately, and compare the final returned trace IDs with the complete expected set.

## Evidence and caveat

An early preprint with controlled comparisons, but only 66 queries, including 50 test queries, from one domain. LLM-assisted labels and timeline reconstruction can introduce errors despite human validation. Transfer to instrumented traces is untested.
