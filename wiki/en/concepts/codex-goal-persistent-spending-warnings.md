---
title: "Codex /goal Persistent Mode and Spending Warnings — Three Handles on Long-Running Agents"
category: concepts
tags: [codex, claude-code, persistent-mode, spending-limit, hooks, framework-watch]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-codex-claude-code-dec15-framework-watch.md"
related:
  - "[[concepts/openai-gpt-6-3-astra-persistent-mode]]"
  - "[[concepts/agent-framework-permission-tightening-dec-2026]]"
status: draft
confidence: medium
---

# Codex /goal Persistent Mode and Spending Warnings — Three Handles on Long-Running Agents

## Read this page easily

Telling an agent "keep working until this goal is done" is now a standard control, not an experiment. You can nudge its direction while it sleeps, and it warns you when spending reaches 70% and 85% of your limit. In another tool, the checking hooks can now see the photos and documents you sent with your prompt.

## One-line definition

The shared theme of the 2026-12-15 harness releases — Codex 0.178's /goal, /persistent and Tab steering plus 70/85% spending warnings; Claude Code 2.1.348's hook attachment inputs and gateway regression fixes; Gemini CLI 0.75 preview's hardened Git and shell checks

## Key points

- Codex's persistent mode formalizes what [[concepts/openai-gpt-6-3-astra-persistent-mode]] previewed, as CLI controls. The core is Tab steering without waking the agent, plus fuller `codex exec --json` reporting of subagent activity (observability).
- Claude Code 2.1.348 fixed, within a day, the gateway 403 and HTTP MCP tool-loss regressions that 2.1.347's tightening introduced — regression-repair speed is now part of the harness workflow.
- The order of controls: permissions (covered 2026-12-15) → cost warnings → observability events. The handles a human holds over parallel agents are being filled in that order.

## Why it matters

For anyone actually running persistent, parallel agents, these releases are operating rules rather than version bumps — goal-based delegation (/goal), budget alarm lines (70/85%) and JSON-event monitoring becoming defaults moves agent failures from "the model got it wrong" toward "the alarms and observability were never switched on."

## Related

- [[concepts/openai-gpt-6-3-astra-persistent-mode]]
- [[concepts/agent-framework-permission-tightening-dec-2026]]

## Sources

- [프레임워크 워치 12-15 — Codex /goal 상시 모드와 지출 경고 70·85%, Claude Code 훅에 첨부 전달 (12-15)](raw/articles/2026-12-16-codex-claude-code-dec15-framework-watch.md)
