---
title: "Repeated evaluation can turn your test set into training data"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-13"
summary: "A held-out test set stops being independent when we repeatedly use its scores to choose the next prompt or retriever. This foundational paper explains the problem and offers a controlled way to reuse a holdout. The practical lesson is to separate rapid tuning feedback from the final evidence used to claim an improvement."
tags: ["evaluation", "adaptive-analysis", "generalization"]
connections: []
featured: false
draft: false
---

Source: [Generalization in Adaptive Data Analysis and Holdout Reuse](https://papers.neurips.cc/paper_files/paper/2015/hash/bad5f33780c42f2588878a9d07405083-Abstract.html) — Cynthia Dwork and colleagues.

## Brief

Dwork and colleagues study adaptive reuse of data. Their Thresholdout algorithm usually returns a training-set estimate, but returns a noisy holdout estimate when disagreement crosses a noisy threshold. Such exceptions consume a finite budget, after which it stops answering.

## Why it matters

My connection to modern agents: repeatedly changing summaries, embedding settings, or prompts after inspecting the same incident scores creates this feedback loop even without model training. A permanently named test split is not automatically independent evidence.

## A design question

Track which incident families informed each tuning decision. Reserve a separate release-audit set and limit feedback from it. Does the improvement survive on untouched incident families after the development leaderboard has saturated?

## Evidence and caveat

High foundational evidence: formal guarantees and a synthetic demonstration, not an agent benchmark. Thresholdout requires its specified noise, budget, sample-size conditions, and independent sampling assumptions; simply hiding a test file does not implement those guarantees. Read the introduction and Section 3, about eight minutes.
