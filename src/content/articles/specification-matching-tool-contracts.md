---
title: "Tool compatibility has a direction"
number: 30
gallery: "research"
medium: "Foundational paper"
date: "2026-12-15"
summary: "This 1997 paper asks when a software component can satisfy a requested behavior. Its plug-in match accepts at least the required inputs and promises at least the required result. My connection to modern agents is simple: a tool that returns a sample of spans may look relevant, but cannot satisfy a request for an exact count."
tags: ["formal-methods", "tool-contracts", "semantic-retrieval"]
connections: []
featured: false
draft: false
---

Source: [Specification Matching of Software Components](https://www.cs.cmu.edu/~wing/publications/ZaremskiWing97.pdf) — Amy Moormann Zaremski and colleagues.

## Brief

Zaremski and Wing define exact and relaxed matches using formal preconditions and postconditions, with Larch Prover examples. Plug-in matching allows weaker input assumptions and stronger output guarantees.

## Why it matters

My application: record whether telemetry results are complete, sampled, paginated, or approximate. A semantic match to the topic does not establish that a tool meets the requested evidence standard.

## A design question

Create paired tasks asking for an exact count and a representative sample. Verify that the planner accepts only tools whose documented guarantees meet each task, even when their names and input shapes match.

## Evidence and caveat

High foundational evidence: precise definitions and an implementation in ACM TOSEM, October 1997. Guarantees depend on formal specifications; an LLM-generated description does not establish a proof about the running API.
