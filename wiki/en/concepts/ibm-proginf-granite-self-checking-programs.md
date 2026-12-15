---
title: "IBM ProgInf — A Small Model That Writes Checkable Programs Instead of Answers"
category: concepts
tags: [ibm, granite, proginf, programmatic-inference, lora, small-models]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-ibm-proginf-granite-self-checking-programs.md"
related:
  - "[[concepts/aleph-alpha-bienenelfe-mini]]"
  - "[[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]"
status: draft
confidence: low
---

# IBM ProgInf — A Small Model That Writes Checkable Programs Instead of Answers

## Start here

Ask a small AI for a direct answer and a wrong one looks just like a right one. IBM changed the method: the model writes a small program that checks its own result, and retries until the checks pass. By IBM's report, the small 3B model then matched a model more than twice its size (8B).

## One-line definition

Programmatic Inference — a small LoRA adapter writes, for each request, a Python program with built-in checks and local retries, and answers by running it; on Granite 4.1 it added 4.7 points at 3B and 5.3 at 8B across seven instruction-following benchmarks (IBM-reported)

## Key points

- The answer format changes from natural language to executable code; check pass/fail becomes a deterministic signal.
- The gain comes from the inference procedure, not from parameters — the same "verifiable intermediate artefact" principle as Mozilla's crash-test gate.
- It opens first where checks can be written as rules: format validation, calculation, classification rules.

## Why it matters

[[concepts/aleph-alpha-bienenelfe-mini]] shrinks models by sparsity; ProgInf shrinks them by changing the procedure. Local-model practicality is not decided by the size race alone, and where business rules are explicit, a large hosted call may be replaceable by a small local model plus a program.

## Related concepts

- [[concepts/aleph-alpha-bienenelfe-mini]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## Sources

- [IBM ProgInf — Granite 4.1 3B matches 8B by writing self-checking programs (Dec 14)](raw/articles/2026-12-15-ibm-proginf-granite-self-checking-programs.md)
