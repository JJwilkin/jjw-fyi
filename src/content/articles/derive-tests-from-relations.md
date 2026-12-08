---
title: "Derive tests from relationships between runs"
number: 30
gallery: "research"
medium: "Technical report"
date: "2026-12-07"
summary: "This 1998 report explains how one successful test can generate others using known relationships between inputs and outputs. It gives a practical foundation for testing systems whose every answer is hard to specify."
tags: ["foundations", "metamorphic-testing", "retrieval-evaluation"]
connections: []
featured: false
draft: false
---

Source: [Metamorphic Testing: A New Approach for Generating Next Test Cases](https://arxiv.org/abs/2002.12543) — T. Y. Chen and colleagues.

## Brief

Chen, Cheung, and Yiu derive follow-up tests from known properties. For example, swapping equations in a linear system should preserve its solution, even though the program takes a different execution path.

## Why it matters

My application to retrieval is to separate exact structured-query contracts from semantic expectations. A paraphrase need not preserve every ranked identifier, even when it should preserve useful evidence for the same question.

## A design question

For each proposed retrieval transformation, document what stays fixed, what changes, and the complete expected comparison. Which relations are guaranteed by query semantics, and which require relevance judgments?

## Evidence and caveat

The original report is from 1998; its arXiv upload is from 2020. This is foundational methodology with worked examples, not evidence about modern agent performance. Passing related tests does not establish correctness. Read the method and examples, about eight minutes.
