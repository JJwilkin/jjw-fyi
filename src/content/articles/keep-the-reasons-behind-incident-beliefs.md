---
title: "Keep the reasons behind incident beliefs"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-22"
summary: "Jon Doyle's 1979 paper describes recording why a program believes something so it can revise dependent conclusions when assumptions change. That offers a useful foundation for incident notes that need to survive corrections."
tags: ["foundations", "provenance", "belief-revision"]
connections: []
featured: false
draft: false
---

Source: [A Glimpse of Truth Maintenance](https://ijcai.org/proceedings/1979/0051.pdf) — Jon Doyle.

## Brief

Doyle's truth-maintenance system represents beliefs and their justifications. When supporting assumptions change, it uses those dependencies to identify affected beliefs and revise the current belief set.

## Why it matters

My connection to observability: an incident summary should retain which traces and assumptions support each conclusion. Correcting a service mapping should trigger review of diagnoses that depended on that mapping, while preserving independently supported claims.

## A design question

Attach evidence identifiers to two incident conclusions, one with an independent supporting source. Invalidate a shared assumption and check that each conclusion is reconsidered according to its remaining support.

## Evidence and caveat

This foundational IJCAI paper presents a symbolic architecture, not an LLM benchmark. A justification graph records support relationships; it does not prove that a model extracted the evidence or inferred causality correctly.
