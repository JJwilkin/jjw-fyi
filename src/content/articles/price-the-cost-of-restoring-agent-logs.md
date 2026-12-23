---
title: "Price the cost of restoring agent logs"
number: 29
gallery: "research"
medium: "Technical article"
date: "2026-12-23"
summary: "Voyage AI's ilogs compresses agent text logs losslessly with a small language model. Its practical tradeoff is storage saved against compute and restoration costs, making cold archives a more natural starting point than interactive search."
tags: ["agent-logs", "lossless-compression", "storage"]
connections: []
featured: false
draft: false
---

Source: [Way faster lossless compression with LLMs](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) — Voyage AI.

## Brief

Voyage describes ilogs, an open-source model-assisted compressor, with exact restoration and cross-device decoding checks. The report compares compression ratio and processing time, and explicitly notes that conventional gzip remains much faster.

## Why it matters

My application to an observability agent: preserve the raw evidence behind summaries in an archive that can actually be restored. Keep frequently queried metadata and identifiers accessible separately, then account for the cost of fetching archived bodies.

## A design question

Compare ilogs with an existing compressor on representative traces. Verify byte-for-byte restoration from a clean environment, and measure restore latency, model dependencies, and total storage plus compute costs.

## Evidence and caveat

These are vendor measurements on small agent-log and Wikipedia samples, with some timings extrapolated. The report notes weaker suitability for numerical system logs and the cost of decoding. Its headline speedup should not be read as a speedup over gzip.
