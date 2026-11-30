---
title: "AG-UI 1.0 — 에이전트와 앱을 잇는 오픈 이벤트 프로토콜, 31개 이벤트 (9-17)"
source_url: "https://andrew.ooo/posts/ag-ui-review-agent-user-interaction-protocol/"
source_type: "analysis"
authors: ["copilotkit"]
published: 2026-09-17
fetched: 2026-11-30
tags: [ag-ui, protocols, agents, frontend, copilotkit, mcp, a2a]
status: raw
---

# AG-UI 1.0 — 에이전트와 앱을 잇는 오픈 이벤트 프로토콜, 31개 이벤트 (9-17)

> AG-UI(Agent-User Interaction Protocol) 1.0은 CopilotKit이 만든 MIT 라이선스 오픈 프로토콜이다. 에이전트 백엔드와 사용자가 보는 앱 사이, 에이전트 앱의 '마지막 1마일'을 표준화한다. 11월 30일 자 AI 뉴스 정리에서 오늘의 주요 스토리로 다시 다뤄졌다.

## 내용

- **방식**: 앱이 RunAgentInput(메시지·프론트엔드가 제공하는 도구·공유 상태·컨텍스트)을 한 번 POST하면, 에이전트가 타입 있는 이벤트 스트림으로 답한다. 텍스트 토큰·도구 호출·추론·상태 패치·서브에이전트 활동·종료 이벤트가 순서대로 흐른다. 어떤 AG-UI 클라이언트든 어떤 AG-UI 에이전트든 렌더링할 수 있다.
- **1.0 스펙**: 31개 이벤트 타입, 8개 패밀리(실행·텍스트 메시지·도구 호출·추론·상태·활동·서브에이전트·패스스루). JSON Schema가 구조의 기준이고 스펙 문서가 동작(순서·생명주기·에러 처리·호환성)의 기준이다. HTTP + 서버 전송 이벤트(SSE) 바인딩이 필수, 바이너리(Protobuf) 바인딩은 선택. 필수 표면은 실행 생명주기(RUN_STARTED·RUN_FINISHED·RUN_ERROR)뿐이라 진입 장벽이 낮다.
- **스택에서의 위치**: MCP가 에이전트에 도구와 컨텍스트를 주고, A2A가 에이전트끼리 협력하게 하며, AG-UI는 에이전트를 사용자에게 데려온다. 세 프로토콜을 한 에이전트가 함께 쓸 수 있다. AG-UI는 UI 설명 형식이 아니다. A2UI·MCP Apps 등이 '무엇을 보여줄지'를 정하면, AG-UI는 그 페이로드를 나르는 실행 파이프다.
- **지원 범위**: LangChain·Google ADK·Microsoft·Pydantic AI·Anthropic Claude Managed Agents·OpenAI Agents SDK·AWS Strands 등 프레임워크 지원, 약 30개 통합. 공식 SDK는 TypeScript·Python·.NET, 커뮤니티 SDK는 Kotlin·Go·Java·Dart·Rust·Ruby·C++·Swift. npm @ag-ui/client·@ag-ui/core 1.0.5, PyPI ag-ui-protocol 1.0.0.
- **인간 개입(HITL)**: 실행 도중 멈춰 프론트엔드에 선택·폼·승인 요청을 구조화해 보내고, 사용자 응답이 올 때까지 연결을 붙잡지 않고 대기한다.
- **공개 시점**: 1.0 스펙은 2026년 9월 17일 동결 스펙과 JSON Schema와 함께 공개됐다. 일부 보도에서는 9월 30일 출시로 표기한다.

## 맥락

- 위키 프로토콜 축 — [[concepts/mcp]]·[[concepts/a2a-protocol]]과 함께 에이전트 스택 3층(MCP·A2A·AG-UI)을 완성하는 페이지. harness·에이전트 UI 관련 페이지와 교차참조할 것.
- 에이전트 프론트엔드·인간 개입(HITL) 패턴 페이지와 묶을 것.
