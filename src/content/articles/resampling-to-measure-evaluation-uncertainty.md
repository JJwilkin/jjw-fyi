---
title: "Resampling to measure evaluation uncertainty"
number: 30
gallery: "research"
medium: "Research paper"
date: "2026-12-02"
summary: "The bootstrap estimates uncertainty by repeatedly resampling observed data and recomputing a statistic. For retrieval evaluation, the useful question is how much an apparent improvement depends on the particular incidents in the test set."
tags: ["evaluation", "statistics", "foundations"]
connections: []
featured: false
draft: false
---

Source: [Bootstrap Methods: Another Look at the Jackknife](https://blogs.helsinki.fi/bk-club/files/2012/05/Efron_Bootstrap_AS1979.pdf) — Bradley Efron.

## Brief

Efron introduces the bootstrap by replacing an unknown population distribution with the observed sample distribution. Sampling with replacement produces new estimates of the statistic of interest. Read the introduction and section 2, particularly the three-step construction on printed page 3.

## Why it matters

My inference: when comparing two retrieval systems, uncertainty around their difference matters more than two isolated headline scores. Resampling matched incident records keeps the comparison tied to the same questions.

## A design question

Store the old and new score together for each incident, then resample whole incident records and recompute the average difference. For related incidents from the same outage, consider that outage the sampling unit. Keep execution variability separate from variation in which incidents were sampled.

## Evidence and caveat

A foundational statistical paper, not an agent benchmark. Its basic construction starts from independent observations, and approximation quality depends on the statistic. Resampling cannot create missing incident types or repair biased relevance judgments; the incident-grouping proposal here is an application, not a claim tested in the paper.
