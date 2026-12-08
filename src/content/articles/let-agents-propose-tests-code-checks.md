---
title: "Let agents propose tests and code check them"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-07"
summary: "An agent proposes related test runs, then ordinary code checks their results. AMoRE makes this workflow concrete, while showing why generated tests still need review."
tags: ["agent-evaluation", "metamorphic-testing", "verification"]
connections: []
featured: false
draft: false
---

Source: [AMoRE: An agentic framework for end-to-end metamorphic testing of web applications](https://arxiv.org/abs/2611.37418) — Andrei Coman and colleagues.

## Brief

AMoRE explores web interfaces, proposes structured test relations, and compiles them into Playwright tests. Replay and verdicts use deterministic code without further model calls.

## Why it matters

The useful transfer to observability is an architecture: let an agent suggest regression cases, but validate their assumptions and preserve the observations behind each verdict.

## A design question

Can an agent propose a trace-query test where applying the same exact filter twice returns the same complete normalized result at a fixed snapshot? Review the proposed relation before promoting it.

## Evidence and caveat

This is a feasibility preprint, not demonstrated fault-detection accuracy. Of 100 attempts, 63 compiled and 48 completed paired execution. None of the 26 failing pairs was a confirmed website defect; invalid relations and brittle observations were common. Read sections 2.1–2.2 and 3.2, about eight minutes.
