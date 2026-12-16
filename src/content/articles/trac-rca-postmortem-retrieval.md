---
title: "Retrieve incident explanations and test their ranking"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-16"
summary: "TRAC-RCA groups nearby telemetry anomalies and retrieves related postmortems to propose possible causes. Its useful lesson is also a warning: including the right cause in a list does not mean ranking it first. For an observability agent, I would keep historical examples separate from current evidence and measure both candidate recall and the final diagnosis."
tags: ["incident-retrieval", "root-cause-analysis", "agent-evaluation"]
connections: []
featured: false
draft: false
---

Source: [Bridging the postmortem gap in microservice root cause analysis using open knowledge retrieval and temporal anomaly synthesis](https://www.nature.com/articles/s41598-026-74766-z) — Dianlin Wang and colleagues.

## Brief

Wang and colleagues combine public postmortems, synthetic system-specific reports, anomaly clustering, and retrieval. Their evaluation finds gains in candidate-set recall, while first-ranked diagnosis remains weaker on some datasets and suspiciousness scores are uncalibrated.

## Why it matters

My application: store whether a retrieved incident was observed or generated, which system it came from, and the telemetry that supports the proposed explanation. A familiar historical narrative should generate a hypothesis to check.

## A design question

Evaluate on incidents held out by date and failure pattern. Compare no retrieval, public reports, and verified internal reports. Measure top-one accuracy separately from top-k recall, and test two unrelated faults occurring close together.

## Evidence and caveat

Medium-high evidence: three benchmark datasets and detailed audits. Upstream anomaly quality limits results; temporal grouping can merge separate incidents. Synthetic reports and residual overlap with training data complicate generalization claims.
