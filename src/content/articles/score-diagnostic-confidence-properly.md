---
title: "Score confidence against what actually happened"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-17"
summary: "A confidence score should be judged against outcomes. Gneiting and Raftery explain scoring rules that reward honest probability estimates in expectation. For an observability agent, I would define the event being predicted, score its probability against verified incident outcomes, and keep that evaluation separate from the decision to take action."
tags: ["calibration", "evaluation", "probabilistic-forecasting"]
connections: []
featured: false
draft: false
---

Source: [Strictly Proper Scoring Rules, Prediction, and Estimation](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf) — Tilmann Gneiting; Adrian E. Raftery.

## Brief

Gneiting and Raftery develop the theory of proper scoring rules, including familiar scores for categorical forecasts and rules for intervals. Strict propriety means that reporting the true predictive distribution uniquely optimizes expected score.

## Why it matters

My application: define a concrete event such as whether a proposed root cause is verified. This makes a confidence number testable and avoids confusing a similarity score with a probability.

## A design question

Compare raw confidence and a separately calibrated version on incidents held out by time. Use Brier or log loss for the defined event, inspect service-level reliability, and evaluate action costs at operational thresholds.

## Evidence and caveat

A foundational statistical treatment, not an LLM benchmark. Proper scores do not repair incorrect outcome labels, distribution shift, or a poorly defined event; decision costs still need a separate evaluation.
