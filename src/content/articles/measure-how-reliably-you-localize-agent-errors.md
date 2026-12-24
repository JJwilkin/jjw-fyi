---
title: "Measure how reliably you localize agent errors"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-24"
summary: "This production study evaluates final recommendations, locates failures within an agent workflow, and checks actions before execution. Its useful warning is that detailed blame can be less reliable than a broad verdict. For our own evaluations, repeat the judging and compare against human labels before trusting exact step attribution."
tags: ["agent-evaluation", "failure-attribution", "verification", "causal-debugging"]
connections: []
featured: false
draft: false
---

Source: [Where Does the Error Live? A Three-Level Framework for Evaluating Multi-Agent Workflows in Production](https://arxiv.org/abs/2612.38007) — Ahmed Elmokashfi and Stefano Costanzo.

## Brief

The authors use incident resolutions to evaluate recommendations, align workflow outputs with the resolution, and verify action trajectories. Agreement between attribution methods falls from kappa 0.631 for broad verdicts to 0.431 for failure classes; exact originating steps are less stable still.

## Why it matters

My inference: keep outcome quality, retrieval failures, synthesis failures, and evaluator disagreement as separate measurements. A precise-looking failure label should not automatically trigger a prompt or index change.

## A design question

On a human-labeled incident set, how often does repeated judging change the failure category or the step blamed?

## Evidence and caveat

This is a single-deployment preprint with closed data. Resolution labels may be anchored by agent advice. The guardrail classifier uses constructed examples with style artifacts and remains in shadow mode; stability is not evidence of production prevention.
