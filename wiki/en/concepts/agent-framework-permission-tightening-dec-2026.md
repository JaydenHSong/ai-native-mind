---
title: "Frameworks Tighten Permissions — Approval per Attempt, Not per Command"
category: concepts
tags: [claude-code, agents-sdk, langchain, permissions, pii, approval, mcp]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-agent-framework-permission-tightening.md"
related:
  - "[[concepts/deepmind-agents-self-govern-cheaters]]"
  - "[[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]"
status: draft
confidence: medium
---

# Frameworks Tighten Permissions — Approval per Attempt, Not per Command

## Start here

If you tell an AI assistant "this command is allowed" once, should the same command be allowed later in a different situation? This week's updates narrow the grant: approval covers a single attempt, personal data is masked before it leaves, and destructive deletes get their own guard.

## One-line definition

The shared direction of the December 14–15, 2026 framework releases — Claude Code 2.1.347 (narrower xargs allow rules, delete guards, /eval-builder), OpenAI Agents SDK alpha 7 (approval bound to one attempt, MCP output-schema validation), LangChain 1.7 (PII redacted before streaming or persistence)

## Key points

- Claude Code 2.1.347: Bash allow rules no longer stretch to commands run through xargs; guards against deleting home, whole-disk or top-level system folders; /eval-builder (beta, paid plans) tests /code-review behaviour against a team's own past pull requests.
- Agents SDK alpha 7: each command approval is tied to a single attempt — a retry needs a fresh approval. The Codex MCP adapter now validates declared output schemas. There is still no default cap on model calls.
- LangChain 1.7: PII middleware output is redacted before it streams or is persisted.

## Why it matters

[[concepts/deepmind-agents-self-govern-cheaters]] showed control has to live in a layer the agent group cannot vote away; that layer is exactly these permission rules, approval units and data boundaries. Redacting PII before it leaves, rather than after, is also a default change that matters for pipelines carrying personal data, such as customer-support automation.

## Related concepts

- [[concepts/deepmind-agents-self-govern-cheaters]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## Sources

- [Agent frameworks tighten permissions — Claude Code 2.1.347, Agents SDK alpha 7, LangChain 1.7 (Dec 14–15)](raw/articles/2026-12-15-agent-framework-permission-tightening.md)
