---
title: "Measure stale evidence beside the right answer"
number: 28
gallery: "research"
medium: "Research paper"
date: "2026-12-22"
summary: "Putting the current fact first does not remove old facts from the rest of the context. StaleBench examines how obsolete evidence can still confuse an agent, and why recognizing versions of the same fact matters."
tags: ["temporal-retrieval", "agent-memory", "entity-resolution"]
connections: []
featured: false
draft: false
---

Source: [StaleBench: Isolating Stale Retrieval in Agent Memory, and Pricing the Fix](https://arxiv.org/abs/2611.19752) — S M Mahbub Murshed.

## Brief

StaleBench evaluates changing facts and compares retrieval freshness with reader answers. It measures stale material in the retrieved set as well as the first result, and studies the cost of recognizing that differently worded statements update the same fact.

## Why it matters

My application to observability: a current deployment record can sit beside an obsolete incident summary. Score the full evidence bundle and resulting diagnosis, not just whether a fresh record reached rank one.

## A design question

Keep the current owner or deployment fact at rank one, then add obsolete versions below it. Measure answer changes and repeat with service aliases to expose entity-resolution failures.

## Evidence and caveat

The preprint releases data and an evaluator, but uses a bounded evolving-fact setting and limited reader models. Its freshness and contamination measures do not establish causal correctness of incident diagnoses. This is distinct from the similarly named answer-freshness candidate already in the ledger.
