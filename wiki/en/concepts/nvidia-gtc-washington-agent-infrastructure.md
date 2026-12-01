---
title: "NVIDIA at GTC Washington — agent skills up to 60% more accurate, Vera RTX PRO Server 200× faster, OpenShell expanded (Dec 1)"
category: concepts
tags: [nvidia, agents, agent-skills, vera-rtx-pro, openshell, groq, cuda-x, gtc]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-nvidia-gtc-washington-agent-infrastructure.md"
related:
  - "[[concepts/harness-engineering]]"
  - "[[patterns/agent-safety-runtime]]"
  - "[[concepts/agent-supply-chain-security]]"
status: draft
confidence: medium
---

# NVIDIA at GTC Washington — agent skills up to 60% more accurate, Vera RTX PRO Server 200× faster, OpenShell expanded (Dec 1)

## Start here

**Analogy**: if an agent is a worker, NVIDIA just shipped the worker's instruction manuals for its tools (skills), the workshop it works in (the server), and the safety fence that keeps it from causing accidents (OpenShell) — all at once. The model is not the hero of this announcement; the infrastructure around the model is.

| Term | Meaning |
|------|------|
| **Agent skill** | A verified bundle of instructions that teaches an agent how to use a specific tool |
| **CUDA-X** | NVIDIA's software stack for running scientific computing, simulation, and similar workloads fast on GPUs |
| **OpenShell** | An open, secure runtime that wraps agents so they operate safely |
| **Vera RTX PRO Server** | An accelerated server built for agent workloads — CPU, GPU, and networking as one package |

## One-line definition

On 2026-12-01, at GTC Washington, D.C., NVIDIA announced a bundle of infrastructure and software that makes the tools agents use faster and strengthens governance over how agents operate: verified agent skills, the Vera RTX PRO Server, an expanded OpenShell, and Groq 3 LPX-based acceleration for security models.

## Key facts

- **NVIDIA-verified agent skills**: verified skills that teach agents how to use specialised tools such as NVIDIA CUDA-X libraries, helping them perform tasks with up to 60% more accuracy, according to the company.
- **Vera RTX PRO Server**: an accelerated computing platform built for agent workloads. It accelerates access to enterprise knowledge and the specialised tools agents use, delivering up to 200× faster performance than x86 CPU-only servers for CUDA-X-accelerated applications. The package is an NVIDIA Vera CPU, RTX PRO 6000 Blackwell Server Edition GPUs, ConnectX-9 SuperNICs, and BlueField-4 DPUs. Systems are offered by Cisco, Dell Technologies, HPE, and Lenovo.
- **OpenShell expanded**: NVIDIA is expanding the OpenShell secure runtime software with new open-source contributions. Anthropic, CrowdStrike, Databricks, EY, IBM, Nous Research, Palantir, Perplexity, Rockwell Automation, ServiceNow, and Skild AI are among the US technology leaders working with NVIDIA on OpenShell to strengthen agent safety.
- **Groq 3 LPX**: cybersecurity leaders CrowdStrike, Cisco, Cloudflare, Fortinet, Palo Alto Networks, and TrendAI have seen agent safety and security model performance up to 20× faster on this platform compared with existing systems, according to the announcement.

## Why it matters (solo-developer view)

1. **Competition is moving from models to infrastructure**: the same direction as the 'harness is becoming the product' flow (Antigravity Orchestrator and others). The differentiator for agent products is shifting from the model to skills, runtimes, and governance.
2. **Skills are becoming verifiable assets**: the claim that "verified skills raise accuracy by 60%" implies a market for evaluating and sharing skills. When building skills yourself, design the verification criteria alongside them.
3. **Safety is moving down into the infrastructure layer**: Anthropic, CrowdStrike, Palantir, and others joining OpenShell means agent safety is becoming the shared runtime's responsibility, not each product's feature. It extends [[patterns/agent-safety-runtime]].
4. **Every figure is company-reported**: 60%, 200×, and 20× are NVIDIA's and the participating companies' numbers, with no independent verification. Measure on your own workload before adopting.

## Contradiction flag (tension)

- **The conditions behind '200×'**: the Vera server's 200× is measured on CUDA-X-accelerated applications against x86 CPU-only servers. Against GPU servers, the gap would be far smaller. The figure must not be quoted without its conditions.
- **The varying temperature of OpenShell participation**: the participant list is long, but the announcement does not say how deeply each company has adopted OpenShell. 'Participating' and 'deploying' are different things.

## Limitations (stated)

- This page is organised from the press release (via GlobeNewswire and Morningstar), with no independently verified figures. Confidence medium.
- The Vera RTX PRO Server's pricing, launch schedule, and benchmark conditions were not in the announcement.

## Related concepts

- [[concepts/harness-engineering]] — the third-generation concept of agent infrastructure design; skills and runtimes are part of the harness
- [[patterns/agent-safety-runtime]] — the runtime for agent security at execution time; NVIDIA OpenShell/Sentry is already covered there
- [[concepts/agent-supply-chain-security]] — the trust model for external tools and skills, connected to the verified-skills trust axis

## Sources

- [NVIDIA at GTC Washington — agent skills up to 60% more accurate, Vera RTX PRO Server 200× faster, OpenShell expanded (Dec 1)](raw/articles/2026-12-01-nvidia-gtc-washington-agent-infrastructure.md)
