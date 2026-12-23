---
title: "Design a fast window for investigations"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-23"
summary: "Gorilla keeps a recent window of monitoring data compressed in memory for fast queries. Its enduring lesson is to design the storage path around how investigations actually access data, while retaining a separate path to older history."
tags: ["foundations", "time-series", "observability"]
connections: []
featured: false
draft: false
---

Source: [Gorilla: A Fast, Scalable, In-Memory Time Series Database](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) — Tuomas Pelkonen; Scott Franklin; Justin Teller; Paul Cavallaro; Qi Huang; Justin Meza; Kaushik Veeraraghavan.

## Brief

Facebook's Gorilla serves recent monitoring time series from memory as a write-through cache. The paper combines specialized timestamp/value compression with availability choices and a production account of interactive monitoring needs.

## Why it matters

My connection to observability agents: an investigation may issue many dependent queries, so slow recent-data reads multiply across the workflow. A fast recent window and a slower historical path should expose their latency and coverage clearly to the planner.

## A design question

Measure the age distribution of evidence accessed during real investigations. Choose a hot-window size from those measurements, then test an incident whose cause lies outside that window.

## Evidence and caveat

The paper provides production experience, but its numerical time-series workload and 26-hour window are not defaults for LLM traces. Compression techniques for measurements do not directly solve searching unstructured span bodies.
