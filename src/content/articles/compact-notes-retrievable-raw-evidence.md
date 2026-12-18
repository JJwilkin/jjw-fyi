---
title: "Keep compact notes with a route back to raw evidence"
number: 29
gallery: "research"
medium: "Technical article"
date: "2026-12-18"
summary: "Anthropic describes agents that keep lightweight references and retrieve detailed context when needed. It also discusses compaction and persistent notes. For an observability agent, I would keep a short investigation state with stable links to raw spans, then test whether the agent can recover important details after compaction."
tags: ["context-engineering", "compaction", "progressive-disclosure"]
connections: []
featured: false
draft: false
---

Source: [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — Anthropic.

## Brief

Anthropic describes just-in-time context retrieval through lightweight identifiers, alongside compaction and structured note-taking for long tasks. It warns that aggressive compaction can discard details whose importance becomes apparent later.

## Why it matters

My application: store the current hypothesis, unresolved questions, and raw-evidence references together. A summary should help navigate the trace store while keeping the underlying record available for a new question.

## A design question

After several compaction cycles, ask a question that needs a previously unimportant span. Measure recovery success, extra queries, and latency, with reference access scoped to the original tenant and user.

## Evidence and caveat

First-party implementation guidance rather than a controlled comparison. Retrieval adds latency, and retained references help only while the source exists and remains accessible. Previously tracked as a candidate; first delivery today.
