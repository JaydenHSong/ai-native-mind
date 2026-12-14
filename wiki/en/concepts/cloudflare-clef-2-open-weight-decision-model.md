---
title: "Clef 2 — An Open-Weight Decision Model That Judges Instead of Generating"
category: concepts
tags: [cloudflare, clef-2, decision-model, open-weights, apache-2-0]
created: 2026-12-13
updated: 2026-12-13
sources:
  - "raw/articles/2026-12-13-cloudflare-clef-2-open-weight-decision-model.md"
related:
  - "[[concepts/semantic-decision-engine]]"
  - "[[concepts/grafana-o11y-gavel-open-weight-agent-judge]]"
  - "[[concepts/cloudflare-clairic-system-one-extraction]]"
status: draft
confidence: medium
---

# Clef 2 — An Open-Weight Decision Model That Judges Instead of Generating

## Start here

Instead of writing long text, this AI only returns a percentage for each possible answer to a yes/no or pick-one question. Each judgement takes about a tenth of a second, and the Apache 2.0 licence lets you download it and run it on your own hardware, so data never has to leave for someone else's server.

## One-line definition

Clef 2 — An Open-Weight Decision Model That Judges Instead of Generating

## Key points

- 57B total parameters on a Qwen MoE backbone. 65,536-token context, up to 32 images per request (up from 4 in generation 1).
- Median latency: 201ms → 109ms on PhishNChips. Workers AI pricing is $0.24/M input with output free, under the identifier `@cf/cloudflare/clef-2`.
- Cloudflare claims first place on 9 of 12 benchmarks in its own table: PhishNChips 99.8 vs Bison 1's 98.1. It trails on ToolRet (65.3 vs 72.9) and on the home-appliance and price categories.
- Weights are on Hugging Face under Apache 2.0, self-hostable via Transformers, vLLM or Docker Model Runner. Active parameter count and VRAM needs are undisclosed, and no independent verification has been cited.

## Why it matters

Clef 2 confirms the pattern, following Grafana's Gavel, of decision models shipping as open weights. Jobs that need judgement without generation — routing, classification, agent verdicts — can now run on owned hardware under Apache 2.0, and free output tokens change the cost curve for agent designs that issue verdict calls in bulk. The undisclosed active parameter count and VRAM needs still leave the local-running envelope unverified.

## Related concepts

- [[concepts/semantic-decision-engine]]
- [[concepts/grafana-o11y-gavel-open-weight-agent-judge]]
- [[concepts/cloudflare-clairic-system-one-extraction]]

## Sources

- [Clef 2 — An Open-Weight Decision Model That Judges Instead of Generating](raw/articles/2026-12-13-cloudflare-clef-2-open-weight-decision-model.md)
