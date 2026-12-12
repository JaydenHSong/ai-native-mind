---
title: "Grafana O11y-1 Flash and Gavel-1 — An Open-Weight Pair: Observability Model and Agent Judge"
category: concepts
tags: [grafana, open-weights, apache-2-0, observability, agent-evaluation]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-grafana-o11y-gavel-open-weight-agent-judge.md"
related:
  - "[[concepts/assay-harness-evolution-testing]]"
  - "[[concepts/llm-evaluation]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Grafana O11y-1 Flash and Gavel-1 — An Open-Weight Pair: Observability Model and Agent Judge

## Start here

Grafana shipped a pair: an AI that watches your systems, and an AI that checks whether the first AI actually did its job. Both can be downloaded and run on your own machines under the free-to-use Apache 2.0 license, so sensitive logs never have to leave for someone else's server.

## One-line definition

Grafana O11y-1 Flash and Gavel-1 — An Open-Weight Pair: Observability Model and Agent Judge

## Key points

- O11y-1 Flash: Qwen3.8-27B fine-tuned on 11,976 turns from real agent sessions; builds dashboards, writes queries and investigates incidents on your own infrastructure. BF16 and FP8, Apache 2.0.
- On the public o11y-bench it passed 52 of 64 tasks (81.3%) in all three attempts, vs 41 (64.1%) for the base model's best. Weights and benchmark are public, so the comparison is reproducible.
- Gavel-1: a decision-model family that reads agent conversations and judges whether instructions were followed. The largest is a cloud preview; Flash and Nano are open weight.
- On the internal JudgeBench: 88 vs 66 for the previous judge, about a quarter of the cost per session, and 1.1s vs 4.5s per verdict.
- Context: 80% of surveyed teams run LLM features; top pains are cost attribution (25%) and unpredictable output quality (23%) — agents fail quietly, which is the problem a judge model answers.

## Why it matters

Agent quality control is becoming a product in its own right. Shipping the maker model and the judge model together — with the judging benchmark public — matches the ASSAY-style verification culture. Apache 2.0 also keeps commercial use clean at any company size.

## Related concepts

- [[concepts/assay-harness-evolution-testing]]
- [[concepts/llm-evaluation]]
- [[concepts/semantic-decision-engine]]

## Sources

- [Grafana O11y-1 Flash·Gavel-1 — 자체 인프라에서 도는 오픈웨이트 관측 모델과 에이전트 심판 모델, Apache 2.0 (12-11)](raw/articles/2026-12-12-grafana-o11y-gavel-open-weight-agent-judge.md)
