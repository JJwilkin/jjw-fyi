---
title: "Load tool contracts when the agent needs them"
number: 29
gallery: "research"
medium: "Engineering article"
date: "2026-12-15"
summary: "Anthropic describes keeping most tool definitions out of the initial context and loading them after discovery. It also shows how concrete call examples explain conventions that a schema leaves ambiguous. For an observability agent, I would compare context savings with discovery failures, then add examples for time ranges and pagination where they improve execution."
tags: ["tool-discovery", "context-engineering", "tool-use"]
connections: []
featured: false
draft: false
---

Source: [Introducing advanced tool use on the Claude Developer Platform](https://www.anthropic.com/research/advanced-tool-use) — Bin Wu / Anthropic.

## Brief

The article implements deferred tool loading and demonstrates input examples for ambiguous API conventions. It also describes programmatic calls; today's reading focuses on discovery and invocation examples.

## Why it matters

My application: keep the commonly needed investigation tools easy to reach, then fetch specialized contracts as needed. This offers a practical way to test how catalog size affects context and task completion.

## A design question

Run the same investigations with all definitions loaded and with deferred loading. Track missed tools, total tokens, time to first useful result, and errors in time-range or pagination arguments.

## Evidence and caveat

Medium evidence: detailed implementation guidance with vendor-run measurements. Treat this as the November 2025 design account, not a statement of current API availability or an independent benchmark.
