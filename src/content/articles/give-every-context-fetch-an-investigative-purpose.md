---
title: "Give every context fetch an investigative purpose"
number: 29
gallery: "research"
medium: "Technical article"
date: "2026-12-24"
summary: "PagerDuty recommends collecting evidence for a specific investigative question. Logs, changes, dependencies, and past incidents help in different ways. For an observability agent, require each new search to explain what it could resolve, then measure whether that search actually improved the diagnosis."
tags: ["context-engineering", "query-planning", "observability", "incident-response"]
connections: []
featured: false
draft: false
---

Source: [Context Is the Second Lever: What an SRE Agent Needs to See](https://www.pagerduty.com/blog/ai/context-is-the-second-lever-what-an-sre-agent-needs-to-see/) — PagerDuty.

## Brief

PagerDuty describes assembling incident context from telemetry, recent changes, runbooks, dependencies, and operational history. It separates reusable service knowledge from incident-specific learning and recommends treating human statements as hypotheses to check.

## Why it matters

My inference: a query plan should state which competing explanations the next result can separate. This gives retrieval a usefulness target beyond semantic similarity.

## A design question

Compare a fixed context bundle with question-driven retrieval on the same incidents. Measure diagnosis accuracy, irrelevant evidence, tokens, and query count.

## Evidence and caveat

This is vendor guidance rather than an independently reproduced study. Its cited benchmark has 17 scenarios and one trial; the article explicitly does not establish statistical significance or transfer to other environments.
