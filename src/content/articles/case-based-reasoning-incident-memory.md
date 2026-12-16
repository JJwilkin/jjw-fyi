---
title: "Turn retrieved incidents into tested experience"
number: 30
gallery: "research"
medium: "Foundational paper"
date: "2026-12-16"
summary: "This 1994 paper describes a cycle of retrieving a past case, adapting its solution, testing it, and retaining useful experience. That is a helpful model for incident memory. My design takeaway is to store which hypothesis was tested and what happened, so an observability agent can learn from failed suggestions as well as successful fixes."
tags: ["case-based-reasoning", "agent-memory", "incident-retrieval"]
connections: []
featured: false
draft: false
---

Source: [Case-Based Reasoning: Foundational Issues, Methodological Variations, and System Approaches](https://www.cs.auckland.ac.nz/~ian/CBR/AICom.pdf) — Agnar Aamodt and colleagues.

## Brief

Aamodt and Plaza organize case-based reasoning around retrieval, reuse, revision, and retention. Their framework treats adaptation and evaluation as explicit parts of learning from earlier problems.

## Why it matters

My application: an incident memory needs the original context, proposed explanation, validation result, and outcome. Keeping these separate lets an agent distinguish a plausible suggestion from an explanation that survived testing.

## A design question

Compare copying a retrieved fix with a workflow that first checks differences in environment and symptoms. Retain failed adaptations with their outcomes, then test whether the agent avoids repeating them on held-out incidents.

## Evidence and caveat

High foundational value as a methodological synthesis with example systems. It predates modern LLMs and supplies a process model, not evidence that a particular embedding or autonomous agent will diagnose correctly.
