---
title: "프레임워크 워치 12-15 — Codex /goal 상시 모드와 지출 경고 70·85%, Claude Code 훅에 첨부 전달 (12-15)"
source_url: "https://www.aicassindra.com/research/2026/12/16/framework-watch-claude-code-2-1-348-prompt-attachments-codex-0-178-goal-spend-gemini-cli-0-75.html"
source_type: "news"
authors: ["aicassindra", "tesseract", "releases-sh"]
published: 2026-12-15
fetched: 2026-12-16
tags: [codex, claude-code, gemini-cli, persistent-mode, spending-limit, hooks, framework-watch]
status: raw
---

# 프레임워크 워치 12-15 — Codex /goal 상시 모드와 지출 경고, Claude Code 훅 첨부 전달 (12-15)

12월 15일 코딩 에이전트 하네스 3종이 같은 날 릴리스됐다. 공통 주제는 '오래·비싸게 도는 에이전트를 사람이 붙잡는 장치'다.

## 내용

- **Codex CLI 0.178.0**: 새 채팅 기본 모델이 GPT-6.3 Astra로. `/goal`을 단독 실행해 목표를 건 뒤 작업을 보내고, `/persistent`로 상시 모드를 켜고 끄며, 에이전트가 자는 동안에도 Tab으로 현재 턴을 조종할 수 있다. 지출 한도의 70%·85%에서 경고. `codex exec --json`이 누락되던 도구 호출·훅 프롬프트·서브에이전트 활동을 보고하게 됐다.
- **Claude Code 2.1.348**: UserPromptSubmit 훅 입력에 프롬프트의 이미지·문서 첨부(파일 경로 포함) 전달. 전날 2.1.347이 낸 회귀 2건 수정 — 게이트웨이·프록시 뒤에서 베타 헤더 403으로 모든 메시지가 실패하던 문제, 짧은 네트워크 끊김 뒤 HTTP MCP 서버가 도구를 잃던 문제. 손상된 설정은 `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`으로 최신 백업 복원 가능.
- **Gemini CLI 0.75 프리뷰**: Git·셸 파싱 안전 검사 강화.

## 맥락

- [[concepts/openai-gpt-6-3-astra-persistent-mode]]에서 본 persistent mode가 Codex CLI의 정식 조작법(/goal + /persistent + Tab 조종)으로 내려왔다 — '자는 에이전트를 깨우지 않고 방향만 트는' 인터페이스가 핵심이다.
- 전날 [[concepts/agent-framework-permission-tightening-dec-2026]]의 권한 조이기에 이어, 오늘은 비용 경고와 관측(JSON 이벤트 보강)이 붙었다. 병렬 에이전트 운용의 통제 장치가 권한→비용→관측 순으로 채워지는 중이다.

## 주의점

- 전부 각 프로젝트 릴리스 노트 인용 기준. Gemini CLI 0.75는 프리뷰다.
