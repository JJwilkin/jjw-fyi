---
title: "A fast query can still miss the newest evidence"
number: 29
gallery: "research"
medium: "Engineering guide"
date: "2026-12-14"
summary: "Qdrant's guide measures search while background optimization catches up after ingestion. One experimental mode improves latency by keeping some newly written points out of search until indexing finishes. An observability agent therefore needs a freshness measure as well as a query-latency measure, especially when investigating a live incident."
tags: ["vector-search", "freshness", "performance-testing"]
connections: []
featured: false
draft: false
---

Source: [Configure Qdrant’s Optimizer for Predictable Search Latency](https://qdrant.tech/documentation/operate-and-maintain/predictable-search-latency/) — Qdrant.

## Brief

Qdrant compares optimizer settings during backlog draining and after optimization settles. Its experimental prevent_unoptimized mode can defer search visibility for newly written points. The guide also examines segment sizing, optimizer concurrency, and cleanup after deletes.

## Why it matters

My proposed application: expose the age of the newest searchable telemetry and the oldest outstanding indexing work. A successful write acknowledgment and an empty semantic-search result do not together prove that no matching event occurred.

## A design question

Insert a uniquely identifiable canary span during ingestion bursts and measure acknowledgment-to-searchable delay. Report that delay with query p95 and missing recent evidence. Compare configurations only when they meet the same freshness target.

## Evidence and caveat

Medium-high practical evidence: explicit measurements, but a vendor benchmark on one node with 1.76 million passages and one query in flight. It studies post-upload draining, not every production traffic pattern. The page has no clear publication date; checked December 14, 2026. Read measurement setup and visibility, segment-size, and vacuum sections, about six minutes.
