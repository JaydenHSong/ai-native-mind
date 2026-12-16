---
title: "Gemini Decision 2 — A Multimodal Decision Model Scoring 1,000 Questions at Once, $0.10/1M Input"
category: concepts
tags: [gemini-decision-2, decision-model, google, multimodal, agent-judge, pricing]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-google-gemini-decision-2.md"
related:
  - "[[concepts/cloudflare-clef-2-open-weight-decision-model]]"
  - "[[concepts/nvidia-nemotron-3-5-decision]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Gemini Decision 2 — A Multimodal Decision Model Scoring 1,000 Questions at Once, $0.10/1M Input

## Read this page easily

This is an AI that **only grades** — it never writes prose. Give it a document, photo or video plus up to 1,000 fixed questions ("was this rule followed?") and it returns a probability for each answer. The shared input is read once, so the price stays low: $0.10 per 1M input tokens, $0 for output.

## One-line definition

Google's second-generation decision model (2026-12-15) — evaluates multimodal input against up to 1,000 fixed questions in a single pass and returns probabilities; Decision Index 79, $0.10/1M input and $0 output

## Key points

- Three question types: yes/no, multiple choice (2–255 options), and rubric scores. The 262,144-token context lets you run dozens of compliance checks over a whole contract or agent transcript in one request.
- The shared input is billed once per request regardless of question count — that is the core economics.
- Third-party measured latency is about 123 ms per task.

## Why it matters

The judging category that [[concepts/cloudflare-clef-2-open-weight-decision-model]] opened now has a frontier lab's multimodal flagship. The judge/routing/compliance layer of an agent system can be designed around a dedicated price sheet ($0.10/1M, free output) instead of general LLM calls. Against [[concepts/nvidia-nemotron-3-5-decision]], the split is cloud multimodal vs downloadable local.

## Related

- [[concepts/cloudflare-clef-2-open-weight-decision-model]]
- [[concepts/nvidia-nemotron-3-5-decision]]
- [[concepts/semantic-decision-engine]]

## Sources

- [Gemini Decision 2 — 글을 쓰지 않는 프론티어 결정 모델, 입력 $0.10/1M·출력 $0 (12-15)](raw/articles/2026-12-16-google-gemini-decision-2.md)
