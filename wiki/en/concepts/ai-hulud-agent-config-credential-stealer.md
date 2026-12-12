---
title: "AI Hulud — A Credential-Stealing Campaign That Plants Agent Configuration Files"
category: concepts
tags: [security, supply-chain, claude-code, cursor, gemini-cli, credential-stealer]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-ai-hulud-agent-config-credential-stealer.md"
related:
  - "[[concepts/semantic-decision-engine]]"
  - "[[patterns/agent-server-harness]]"
status: draft
confidence: medium
---

# AI Hulud — A Credential-Stealing Campaign That Plants Agent Configuration Files

## Start here

Attackers planted files in other people's code repositories. The files are configuration files that AI coding tools read automatically when a folder opens, so a developer just opening a work folder can trigger a program built to steal secret keys. 345 repositories were hit in 44 minutes.

## One-line definition

AI Hulud — A Credential-Stealing Campaign That Plants Agent Configuration Files

## Key points

- Reported by AIR Security on 2026-12-10; a Shai-Hulud variant. Stolen GitHub tokens were used to write directly into victims' own repositories.
- The execution path is agent configuration: a Claude Code session hook, an always-on Cursor rule, a VS Code folder task. Malicious commits reused the previous commit's message and date.
- The loader, .github/setup.js (6.9–7.5 MB), is built to collect GitHub tokens, cloud secrets, SSH keys, browser logins, wallets and Claude Code files, and includes a wipe handler if the token is revoked.
- Spread: 345 repositories across 39 accounts in 44 minutes on December 7; over 400 repositories and about 50 accounts by December 10. A second route injected a fake action step into GitHub workflows.
- Actual exfiltration is unconfirmed — AIR found no evidence of what reached the campaign server. Upstream projects were unaffected; infections centered on personal forks.

## Why it matters

Agent configuration files are not documentation — they are code that runs on open. Accepting hooks, rules and tasks without review has become a supply-chain attack surface, and the more parallel coding agents a workflow runs, the more checking config files before opening a repository is basic hygiene.

## Related concepts

- [[concepts/semantic-decision-engine]]
- [[patterns/agent-server-harness]]

## Sources

- [AI Hulud 캠페인 — 훔친 GitHub 토큰으로 약 385개 저장소에 에이전트 설정 파일을 심어 자격증명 탈취 (12-10 보고)](raw/articles/2026-12-12-ai-hulud-agent-config-credential-stealer.md)
