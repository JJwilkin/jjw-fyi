---
title: "Make telemetry metadata cheap to query"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-23"
summary: "CloudTS separates telemetry metadata from measurement data and organizes both for cloud storage. For an observability agent, finding the right series cheaply can matter as much as compressing the measurements themselves."
tags: ["telemetry-storage", "metadata", "query-engines"]
connections: []
featured: false
draft: false
---

Source: [An Efficient Cloud Storage Model with Compacted Metadata Management for Performance Monitoring Timeseries Systems](https://www.usenix.org/system/files/fast26-zhang-kai.pdf) — Kai Zhang; Tianyu Wang; Zili Shao.

## Brief

CloudTS uses a global tag dictionary, compact series-to-tag mappings, and grouped data objects. Its FAST 2026 evaluation examines production time-series data and synthetic workloads on Amazon S3, targeting metadata redundancy and unnecessary reads.

## Why it matters

My application to observability agents: repeated exploratory queries often select a few services and time ranges. Measure how many objects and metadata bytes the agent reads before it reaches the relevant evidence.

## A design question

Replay representative incident investigations against two object layouts. Compare complete query results, bytes fetched, object requests, and latency while varying label churn and series cardinality.

## Evidence and caveat

This is peer-reviewed systems research with a prototype, but the workloads concern time series rather than arbitrary LLM spans or vector search. Reported gains depend on the storage layout and baselines; test with your own query patterns.
