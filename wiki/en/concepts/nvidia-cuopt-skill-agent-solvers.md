---
title: "NVIDIA's cuOpt Skill — A Domain Loop Where Agents Invent Optimisation Solvers"
category: concepts
tags: [nvidia, cuopt, mip, claude-code, codex, skill, optimization]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-nvidia-cuopt-skill-agent-solvers.md"
related:
  - "[[concepts/superpowers-skills-plugin-evaluation]]"
  - "[[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]"
status: draft
confidence: low
---

# NVIDIA's cuOpt Skill — A Domain Loop Where Agents Invent Optimisation Solvers

## Start here

Finding the best combination — delivery routes, factory production plans — explodes into more cases than a person can check. NVIDIA gave AI coding assistants a structured work order (a skill) for this class of problem, and the assistants wrote their own programs that reached near-optimal answers. The cost was a few tens of dollars per run.

## One-line definition

cuopt-mip-algorithm-discovery — an NVIDIA skill that walks coding agents (Claude Code, Codex) through reformulation, parameter tuning and custom heuristics to build reusable mixed-integer programming solvers

## Key points

- On the carvalho2022 production-planning benchmark, an agent cut the average optimality gap from 86.2% to 0.67% on held-out instances within a 3-hour budget for about $32 in API calls.
- Across 16 FrontierOR tasks (64 held-out instances), Claude Code reached optimality on 37 of 64 and Codex on 23 of 64; per-task costs ran $5–$50.
- The output is reusable solver code, not a one-off answer.

## Why it matters

[[concepts/superpowers-skills-plugin-evaluation]] warned that general procedure skills can tax a strong model. This skill is different: it encodes a verifiable domain loop (the gap is a number), so agent exploration converts into results. The hypothesis it offers: a skill's value depends less on whether it prescribes procedure and more on whether the loop can measure its own progress. Logistics and production optimisation also touch ecommerce operations directly.

## Related concepts

- [[concepts/superpowers-skills-plugin-evaluation]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## Sources

- [NVIDIA cuOpt skill — Claude Code and Codex invent mixed-integer programming solvers (Dec 14)](raw/articles/2026-12-15-nvidia-cuopt-skill-agent-solvers.md)
