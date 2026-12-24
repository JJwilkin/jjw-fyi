---
title: "Retrieve successful traces as diagnostic controls"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-24"
summary: "Pinpoint compares the components used by successful and failed requests to identify likely faults. Its modern lesson is to retrieve healthy examples as well as failures. For an agent investigating traces, comparable successful executions may help rule out a popular but innocent component."
tags: ["distributed-tracing", "causal-debugging", "cohort-analysis", "observability"]
connections: []
featured: false
draft: false
---

Source: [Pinpoint: Problem Determination in Large, Dynamic Internet Services](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/roc-pinpoint-ipds.pdf) — Mike Y. Chen, Emre Kiciman, Eugene Fratkin, Armando Fox, and Eric Brewer.

## Brief

Pinpoint records request outcomes and the components each request used, then clusters those observations to identify likely faulty components. Its fault-injection experiments compare this approach with detection and dependency analysis that do not use successful requests in the same way.

## Why it matters

My inference: extend semantic trace search with a matched-success query. Control for operation, version, tenant, and time before asking the agent what differs between the cohorts.

## A design question

Does adding matched successful traces reduce false accusations against shared components compared with giving the agent only similar failures?

## Evidence and caveat

This DSN 2002 study used a J2EE test application. Always-co-occurring components remain hard to distinguish, and faults that corrupt state across requests violate its assumptions. Correlated participation does not prove causation.
