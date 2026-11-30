---
title: "AG-UI — the open event protocol between agents and apps (1.0)"
category: concepts
tags: [ag-ui, protocols, agents, frontend, copilotkit, mcp, a2a]
created: 2026-11-30
updated: 2026-11-30
sources:
  - "raw/articles/2026-11-30-ag-ui-1-0-agent-frontend-protocol.md"
related:
  - "[[concepts/mcp]]"
  - "[[concepts/a2a-protocol]]"
  - "[[concepts/tool-use]]"
status: draft
confidence: medium
---

# AG-UI — the open event protocol between agents and apps (1.0)

## Start here

**Analogy**: imagine a live broadcast relay between the back room where an agent works and the screen a person watches. Until now, every agent talked to the screen differently, so building a screen meant rewiring the connection for each agent. Now 31 standard message types are defined — "started", "text arriving", "used a tool", "finished" — so any screen can attach to any agent right away.

| Term | Meaning |
|------|------|
| **AG-UI** | Agent-User Interaction Protocol — the contract between an agent and the user's screen |
| **Event stream** | A way of sending what happens in order, little by little, as it occurs — text arrives token by token |
| **RunAgentInput** | The first request the app sends the agent — the conversation so far, the tools on offer, and shared state, all in one |
| **Frontend tools** | Tools executed on the screen side — a confirmation card or a map the agent asks the app to run |
| **HITL (human-in-the-loop)** | The agent pauses mid-run, asks a person, and continues once the answer arrives |

## One-line definition

AG-UI (Agent-User Interaction Protocol) is an MIT-licensed open protocol from CopilotKit that standardises the connection between an agent backend and the app a user sees, as a stream of 31 typed events. The 1.0 specification shipped on September 17, 2026, with a frozen spec and a JSON Schema.

## Key facts

- **How it works**: the app POSTs a `RunAgentInput` (messages, the tools the frontend offers, shared state, context) once, and the agent answers with a stream of typed events. Text tokens, tool calls, reasoning, state patches, subagent activity, and termination events flow in order. Any AG-UI client can render any AG-UI agent.
- **The 1.0 spec**: 31 event types in eight families (runs, text messages, tool calls, reasoning, state, activity, subagents, passthrough). The JSON Schema is authoritative for structure; the spec text is authoritative for behaviour (ordering, lifecycle, error handling, compatibility). HTTP + Server-Sent Events is the mandatory binding; a binary (Protobuf) binding is optional. The mandatory surface is only the run lifecycle (`RUN_STARTED`, `RUN_FINISHED`, `RUN_ERROR`), so the barrier to entry is low.
- **Its place in the stack**: MCP gives agents tools and context, A2A lets agents cooperate with other agents, and AG-UI brings agents to users. One agent can use all three. AG-UI is not a UI description format: A2UI and MCP Apps decide *what* to show, while AG-UI is the runtime pipe that carries those payloads.
- **Adoption**: framework support spans LangChain, Google ADK, Microsoft, Pydantic AI, Anthropic's Claude Managed Agents, the OpenAI Agents SDK, AWS Strands, and others — roughly 30 integrations. Official SDKs are TypeScript, Python, and .NET; community SDKs cover Kotlin, Go, Java, Dart, Rust, Ruby, C++, and Swift. npm `@ag-ui/client` and `@ag-ui/core` are at 1.0.5; PyPI `ag-ui-protocol` is at 1.0.0.
- **Human-in-the-loop (HITL)**: mid-run, the agent can pause and send a structured prompt to the frontend — a choice, a form, an approval request — and wait for the user's response without holding the connection open.

## Why it matters (solo-developer view)

1. **The last empty slot in the agent stack is filled**: after [[concepts/mcp]] (tools) and [[concepts/a2a-protocol]] (agent-to-agent), the agent-to-user layer now has a standard too. Building a screen no longer means writing a new connector per framework.
2. **Frontend and backend can change independently**: as long as the event contract holds, you can swap the agent framework without touching the screen, or the reverse. For a solo developer, "easy to change later" is speed.
3. **HITL is supported at the protocol level**: approval, choice, and form requests are events, so control devices such as "always ask before paying" do not have to be rebuilt per screen. It points the same way as the spending limits in [[patterns/agentic-commerce]].
4. **The ecosystem still leans towards CopilotKit**: the spec is open, but integrations and clients are largely driven by CopilotKit. Using the standard does not by itself remove vendor dependence — use it with that in mind.

## Limitations (stated)

- Sources disagree on the 1.0 date — September 17 (spec freeze) versus September 30 (launch coverage) are mixed up.
- SDK versions and integration counts are verified as of November 21, 2026, and change quickly.
- Authentication and authorisation are left to the transport layer and the application, not the protocol — AG-UI alone does not solve security.
- Confidence is medium — the spec, registries, and several reviews agree, but real-world adoption scale is not yet verified.

## Related concepts

- [[concepts/mcp]] — the agent-to-tools layer; AG-UI sits alongside it in the agent stack
- [[concepts/a2a-protocol]] — the agent-to-agent layer; AG-UI sits alongside it in the agent stack
- [[concepts/tool-use]] — frontend tools are an extension of tool calls, executed on the screen side
- [[patterns/agentic-commerce]] — HITL approval requests point the same way as agentic commerce controls

## Sources

- [AG-UI 1.0 — the open event protocol between agents and apps, 31 events (Sep 17)](raw/articles/2026-11-30-ag-ui-1-0-agent-frontend-protocol.md)
