---
title: "Separate approximate history from incident evidence"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-23"
summary: "PrvTel retains a compact model of telemetry instead of every original record. That can support approximate historical analysis, but an agent must know when it is seeing modeled data rather than the exact evidence from an incident."
tags: ["telemetry-retention", "approximate-queries", "privacy"]
connections: []
featured: false
draft: false
---

Source: [PrvTel: Lightweight Models for Private and Accurate Telemetry Data Retention](https://www.usenix.org/system/files/nsdi26-zhou-yajie.pdf) — Yajie Zhou; Fuheng Zhao; Eric Wang; Ayse K. Coskun; Divyakant Agrawal; Amr El Abbadi; Zaoxing Liu.

## Brief

PrvTel learns a domain-specialized generative model for telemetry retention, using field-aware encodings and a correlation-aware training objective. The NSDI 2026 paper evaluates privacy, query accuracy, and ownership costs across real and synthetic workloads.

## Why it matters

My application to agent tooling: label whether an answer comes from raw records or a modeled historical distribution. A useful estimate of past traffic is not a recovered span that can support an exact incident claim.

## A design question

Evaluate aggregate historical queries and rare-incident queries separately. Record approximation error and require raw evidence links whenever the agent makes a claim about a specific execution.

## Evidence and caveat

The paper provides formal differential-privacy analysis and empirical evaluation. Its generated data is not lossless reconstruction; aggregate accuracy does not establish preservation of rare causal sequences or individual records. The proposed tool boundary is my design inference.
