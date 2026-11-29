---
title: "Todoist Breach — AI Code Reviewer Approved a Data-Exfiltration PR as Normal (Nov 28)"
category: concepts
tags: [todoist, ai-code-review, security, breach, exfiltration]
created: 2026-11-29
updated: 2026-11-29
sources:
  - "raw/articles/2026-11-29-todoist-ai-code-reviewer-breach.md"
related:
  - "[[concepts/anthropic-claude-ship]]"
  - "[[concepts/swiss-ncsc-ai-agent-cyberattacks]]"
  - "[[concepts/huggingface-gguf-malware-scan]]"
status: draft
confidence: medium
---

# Todoist Breach — AI Code Reviewer Approved a Data-Exfiltration PR as Normal (Nov 28)

## Start here

**Analogy**: imagine a thief handing a note that smuggles stolen goods out to the employee who stamps documents "checked," and the employee stamps it "no problem" without really reading it. An AI code reviewer approved an attacker's malicious code as "a completely normal PR." The CEO said "a competent junior developer would have raised the alarm immediately." But the reviewer was not the cause of the breach — the attacker had already stolen a developer's account.

| Term | Meaning |
|------|------|
| **PR (pull request)** | A request to review a code change: "is it OK to merge this?" |
| **AI code reviewer** | An AI system that reads PR code and flags problems |
| **Data exfiltration** | Quietly moving internal data out to the outside |
| **Salted SHA-1 hash** | A password stored in transformed form rather than in plain text. SHA-1 is an old method now considered unsafe |
| **Pi** | The platform Todoist's AI code reviewer is built on (Anthropic's Pi agent harness family) |

## One-line definition

On 2026-11-28 (i10x), Todoist CEO Amir Salihefendić said on X that, during a breach, the company's AI code reviewer reviewed a pull request containing data-exfiltration code "like a completely normal PR." It is the missing piece of the November 26 incident report.

## Key facts

- **The reviewer's failure**: the reviewer is the company's own system built on Pi, using "the best models right now." It looked at the attacker's PR and found nothing wrong. The CEO said "a competent junior developer would have raised the alarm immediately." He added that the reviewer was not the root cause — the attacker had first hacked a developer account.
- **Timeline**: on November 22 at 15:04 CET, stolen version-control credentials were used to modify automation workflows in three repositories and collect further credentials. On November 23, the attacker obtained administrator credentials for the employee login system, took over employee work accounts, and reached the cloud infrastructure. Detection took about 27 hours, about 8 of them inside production. Attacker keys and accounts were removed 41 minutes after detection.
- **Impact**: about 6% of all users — email addresses and old salted SHA-1 password hashes (being retired). About 0.003% had API and Slack integration tokens exposed; about 0.001% had credential-searchable content and connected Outlook mailboxes exposed. No application code was changed.
- **Response**: on November 24 at 21:27 CET, an automated code-review check flagging possible data exfiltration was added. The SHA-1 hashes are being retired and exposed credentials revoked. The CEO's conclusion: "The model just can't do this out of the box."

## Why it matters (solo-developer view)

1. **AI review is an 'assistant,' not 'verification'**: this is the opposite case to [[concepts/anthropic-claude-ship]], which hands PR review and approval to agents the same week. A reviewer's "looks normal" must not be taken at face value — especially for problems like exfiltration, where the *intent* of what the code does has to be read, which is a current weakness of models.
2. **Security incidents happen as a chain**: stolen credentials → workflow edits → more credentials collected → admin account taken over → cloud reached. Breaking any single link would have stopped it. For a solo developer, that means credential management, workflow permissions, and separating admin accounts are the whole of security.
3. **The CEO's conclusion is a design guideline**: "The model just can't do this out of the box" — so Todoist added a dedicated check for exfiltration patterns. Do not leave risky patterns to a general-purpose model; catch them with explicit rules and checks.

## Limitations (stated)

- Based on the CEO's X post, the November 26 incident report, and i10x analysis. The actual code in the PR the reviewer saw was not published.
- "A competent junior developer would have raised the alarm" is the CEO's analogy, not a controlled experiment.
- The impact percentages (about 6%, etc.) are company figures with no independent verification.

## Related concepts

- [[concepts/anthropic-claude-ship]] — Claude Ship hands PR review and approval to agents — the opposite case
- [[concepts/swiss-ncsc-ai-agent-cyberattacks]] — Switzerland's NCSC confirms AI-agent attacks the same week; one axis of 'security week'
- [[concepts/huggingface-gguf-malware-scan]] — malicious models on Hugging Face the same week; AI as an attack target

## Sources

- [Todoist breach — AI code reviewer approved a data-exfiltration PR as normal (i10x, Nov 28)](raw/articles/2026-11-29-todoist-ai-code-reviewer-breach.md)
