---
title: "Include correlated logs when building trace evidence"
number: 29
gallery: "research"
medium: "Engineering article"
date: "2026-12-16"
summary: "OpenTelemetry describes a gradual move toward recording new events through the Logs API while preserving their connection to spans. Existing span-event data remains valid. My indexing implication is to gather both representations before summarizing an investigation, preserve their source IDs, and check that compatibility exports do not count the same event twice."
tags: ["opentelemetry", "telemetry-indexing", "trace-log-correlation"]
connections: []
featured: false
draft: false
---

Source: [Deprecating Span Events API](https://opentelemetry.io/blog/2026/deprecating-span-events/) — Liudmila Molkova and colleagues.

## Brief

The maintainers describe replacing overlapping event-emission APIs with trace-correlated log events and compatibility paths for existing span views. The plan preserves existing event data and recommends checking backend visibility during upgrades.

## Why it matters

My application: a trace-only summarizer could omit an exception delivered through the log pipeline. The evidence bundle should join on trace and span identifiers while preserving timestamps, event names, source representation, and access scope.

## A design question

Emit one controlled exception as a span event, as a correlated log, and through a compatibility configuration. Verify that retrieval retains the same evidence and counts it once; repeat with delayed log arrival.

## Evidence and caveat

High primary-source authority for the migration direction, not a benchmark. SDK and backend rollout varies; verify the deployed versions instead of assuming the announcement means every implementation has changed.
