---
title: "Allen’s intervals for span search"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-11-30"
summary: "A span is an interval, not just a timestamp. Allen’s classic paper distinguishes relations such as before, meets, overlaps, and during, and represents uncertainty as several possible relations. That gives trace search a clearer vocabulary for concurrent work and boundary cases."
tags: ["temporal-reasoning", "knowledge-representation", "observability"]
connections: []
featured: false
draft: false
---

Source: [Maintaining Knowledge about Temporal Intervals](https://cse.unl.edu/~choueiry/Documents/Allen-CACM1983.pdf) — James F. Allen.

## Brief

Allen represents temporal knowledge as relations between intervals. Thirteen mutually exclusive relations cover an ordered pair; uncertain knowledge can retain multiple possibilities. Constraints propagate through a network of intervals. Read the interval definitions and Figures 1 through 4.

## Why it matters

My inference: this vocabulary helps make natural-language span queries testable. A call ending exactly when another starts differs from an overlapping call, while temporal containment alone does not establish a parent-child trace relationship.

## A design question

Create examples for before, meets, overlaps, during, and equal intervals. Define how timestamp precision and clock uncertainty affect the accepted relations. Compare the full relation set rather than forcing every uncertain pair into a single label.

## Evidence and caveat

A foundational knowledge-representation paper from November 1983, not an LLM or telemetry benchmark. Its formal relations describe time, not causal influence. Applying them to distributed traces requires explicit decisions about clocks and incomplete spans.
