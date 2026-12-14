---
title: "Dexter-1 — A Big Model Plans, a 0.8B Model Moves the Mouse"
category: concepts
tags: [steelman-labs, dexter-1, computer-use, planner-executor, open-model]
created: 2026-12-13
updated: 2026-12-13
sources:
  - "raw/articles/2026-12-13-steelman-dexter-1-cursor-model.md"
related:
  - "[[concepts/ai-orchestration]]"
  - "[[concepts/openai-gpt-6-3-astra-persistent-mode]]"
  - "[[concepts/persistent-agent]]"
status: draft
confidence: low
---

# Dexter-1 — A Big Model Plans, a 0.8B Model Moves the Mouse

## Start here

This is a very small AI whose only job is watching the screen and clicking the mouse. A big AI does the hard thinking, and this small one just carries out short orders like 'click this button', acting as the hands. It runs on a single gaming graphics card, so the expensive big AI does not have to stay in the loop.

## One-line definition

Dexter-1 — A Big Model Plans, a 0.8B Model Moves the Mouse

## Key points

- A 0.8B-parameter open model that takes the screen as video input and drives the cursor in response to short instructions such as 'click this button'.
- It forms the executor layer under a larger planner model. Paired with an OpenAI planner, it reportedly matched a leading coding agent on a hard benchmark at lower cost (benchmark name and figures not stated).
- Runs on a single gaming graphics card.

## Why it matters

Most of a computer-use agent's cost leaks away in the look-and-click loop. Splitting the executor into a 0.8B local model reserves the frontier model for planning and hard judgement — the planner-executor split moving from prompt design down to model size and placement. The longer agents run, Astra-style, the more this split is worth.

## Related concepts

- [[concepts/ai-orchestration]]
- [[concepts/openai-gpt-6-3-astra-persistent-mode]]
- [[concepts/persistent-agent]]

## Sources

- [Dexter-1 — A Big Model Plans, a 0.8B Model Moves the Mouse](raw/articles/2026-12-13-steelman-dexter-1-cursor-model.md)
