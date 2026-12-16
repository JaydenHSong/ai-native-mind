---
title: "Codex /goal 상시 모드와 지출 경고 — 오래 도는 에이전트를 붙잡는 장치 3종"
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

# Codex /goal 상시 모드와 지출 경고 — 오래 도는 에이전트를 붙잡는 장치 3종

## 쉽게 읽기

AI 에이전트에게 "이 목표를 끝낼 때까지 계속 일해"라고 맡기는 기능이 정식 조작법이 됐다. 자는 동안에도 방향만 살짝 틀어 줄 수 있고, 돈이 한도의 70%·85%에 닿으면 먼저 경고해 준다. 다른 도구에서는 사람이 보낸 사진·문서를 검사 장치(훅)가 같이 볼 수 있게 됐다.

## 한줄 정의

2026-12-15 하네스 릴리스 3종의 공통 주제 — Codex 0.178의 /goal·/persistent·Tab 조종과 지출 경고 70/85%, Claude Code 2.1.348의 훅 첨부 전달과 게이트웨이 회귀 수정, Gemini CLI 0.75 프리뷰의 Git·셸 안전 검사

## 핵심 내용

- Codex의 상시 모드는 [[concepts/openai-gpt-6-3-astra-persistent-mode]]에서 예고된 persistent mode의 CLI 정식화다. 핵심은 깨우지 않고 조종하는 Tab 스티어링과, `codex exec --json`의 서브에이전트 활동 보고 보강(관측)이다.
- Claude Code 2.1.348은 전날 권한 조이기(2.1.347)가 낸 게이트웨이 403·MCP 도구 소실 회귀를 하루 만에 고쳤다 — 하네스 변경 속도가 빠른 만큼 회귀 복구 속도도 워크플로의 일부가 됐다.
- 통제 장치의 순서: 권한(12-15 정리) → 비용 경고 → 관측 이벤트. 병렬 에이전트 운용에서 사람이 붙잡을 손잡이가 이 순서로 채워지고 있다.

## 왜 중요한가

상시·병렬 에이전트를 실제로 굴리는 사람에게 이 릴리스들은 버전업이 아니라 운용 규칙이다 — 목표 단위 위임(/goal), 예산 경보선(70/85%), JSON 이벤트 기반 감시가 기본 설정으로 들어오면, 에이전트 운용의 실패는 '모델이 틀려서'보다 '경보·관측을 안 켜서' 생기는 쪽으로 이동한다.

## 관련 개념

- [[concepts/openai-gpt-6-3-astra-persistent-mode]]
- [[concepts/agent-framework-permission-tightening-dec-2026]]

## 참고 소스

- [프레임워크 워치 12-15 — Codex /goal 상시 모드와 지출 경고 70·85%, Claude Code 훅에 첨부 전달 (12-15)](raw/articles/2026-12-16-codex-claude-code-dec15-framework-watch.md)
