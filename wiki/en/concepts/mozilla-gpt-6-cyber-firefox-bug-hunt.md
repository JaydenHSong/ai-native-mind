---
title: "Mozilla's GPT-6 Cyber Bug Hunt — Crash Reproduction and a Second Agent as the Gate"
category: concepts
tags: [mozilla, firefox, gpt-6-cyber, codex-sdk, security, agent-verification]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-mozilla-gpt-6-cyber-firefox-bug-hunt.md"
related:
  - "[[concepts/assay-harness-evolution-testing]]"
  - "[[patterns/ai-code-review]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: low
---

# Mozilla's GPT-6 Cyber Bug Hunt — Crash Reproduction and a Second Agent as the Gate

## Start here

An AI was set loose on a large program's security holes and found 146 of them in about three weeks. The trick was not raw skill alone. A claim did not count unless it came with a test that actually crashed the program, a second AI checked the work, and two human engineers signed off at the end.

## One-line definition

Mozilla's GPT-6 Cyber bug hunt — an agentic security-audit workflow gated on deterministic crash reproduction and second-agent verification that found 146 Firefox bugs, 17 of them high severity

## Key points

- A thin Python wrapper on the Codex SDK ran selected-code scans, commit scans and known-bug pattern searches, with one agent per target working in its own VM with the Firefox source and Mozilla's fuzzing tools.
- A finding counted only with a test case that actually crashes Firefox. A second agent then checked validity, whether the first agent had altered code to manufacture the crash, and severity against Mozilla's threat model. The pipeline also drafts a suggested patch.
- Two human review stages remain before merge. A variant scan over 198 targets derived from high-severity bugs patched in 2023 produced 14 more bugs, three of them high severity.

## Why it matters

This is field evidence that the bottleneck in agent output is verification, not generation. Requiring reproducible evidence — a crashing test — collapses the cost of false positives and changes the economics of maintaining a large, heavily attacked codebase. The same principle applies to parallel agent operations: an agent's report is a lead until it is reproduced or cross-checked. The figures come through secondary reporting, so confidence is low.

## Related concepts

- [[concepts/assay-harness-evolution-testing]]
- [[patterns/ai-code-review]]
- [[concepts/llm-evaluation]]

## Sources

- [Mozilla, GPT-6 Cyber 에이전트 워크플로로 Firefox 버그 146개 발견](raw/articles/2026-12-14-mozilla-gpt-6-cyber-firefox-bug-hunt.md)
