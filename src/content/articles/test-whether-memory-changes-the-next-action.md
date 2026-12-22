---
title: "Test whether memory changes the next action"
number: 27
gallery: "research"
medium: "Research paper"
date: "2026-12-22"
summary: "A memory system can recover a fact without using it correctly. DC-Bench tests paired histories where changing one earlier fact should change the next action, giving a useful pattern for testing incident investigation agents."
tags: ["agent-memory", "evaluation", "counterfactual-testing"]
connections: []
featured: false
draft: false
---

Source: [DC-Bench: Does Agent Memory Keep What Decisions Depend On?](https://arxiv.org/abs/2612.01503) — Leon Oks; Kelvin Li; Wei Lin; Dhruv Pendharkar; Leonid Karlinsky; Trevor Darrell; Roei Herzig.

## Brief

DC-Bench separates information recovery from decision use across 800 paired trajectories. Both histories in a pair share the current observation and task, but an earlier difference requires a different next action; both answers must be correct to receive credit.

## Why it matters

My application to observability: test whether a remembered rollback outcome changes the next debugging step. Finding the relevant span should be scored separately from correctly deciding what to investigate next.

## A design question

Create two incident histories that differ only in whether a rollback succeeded. Keep the current alert identical, and require the agent to recover that outcome and choose the appropriate next investigation in both cases.

## Evidence and caveat

The preprint provides controlled tests and method comparisons. Fixed histories, programmed action rules, and reader/policy choices limit transfer to open-ended production incidents; this is a test design to adapt, not a production success estimate.
