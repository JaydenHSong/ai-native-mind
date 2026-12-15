---
title: "프레임워크 권한 조이기 — 승인은 '명령'이 아니라 '시도' 단위로"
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

# 프레임워크 권한 조이기 — 승인은 '명령'이 아니라 '시도' 단위로

## 쉽게 읽기

AI 도우미에게 "이 명령은 실행해도 돼"라고 한 번 허락하면, 나중에 같은 명령을 다른 상황에서 또 실행해도 되는지가 문제였다. 이번 업데이트들은 허락의 범위를 좁힌다 — 허락은 한 번의 시도에만 유효하고, 개인정보는 밖으로 나가기 전에 가려지며, 위험한 삭제에는 별도 방벽이 생겼다.

## 한줄 정의

2026-12-14~15 프레임워크 릴리스의 공통 방향 — Claude Code 2.1.347(xargs 허용 규칙 축소·삭제 가드·/eval-builder), OpenAI Agents SDK alpha 7(시도 단위 승인·MCP 출력 스키마 검증), LangChain 1.7(스트리밍·저장 전 PII 가리기)

## 핵심 내용

- Claude Code 2.1.347: 허용 규칙이 xargs 경유 명령까지 뻗지 않게 축소, 홈·디스크·시스템 폴더 삭제 가드, 과거 PR로 코드리뷰 동작을 재는 /eval-builder 베타.
- Agents SDK alpha 7: 승인이 시도 1회에만 묶임. MCP 어댑터가 선언된 출력 스키마를 검증. 단 모델 호출 횟수 상한은 여전히 없음.
- LangChain 1.7: PII 미들웨어 출력이 스트리밍·저장 전에 가려진다.

## 왜 중요한가

[[concepts/deepmind-agents-self-govern-cheaters]]가 보여준 대로 통제는 에이전트 집단 바깥 층에 있어야 하는데, 그 층이 바로 이 권한 규칙·승인 단위·데이터 경계다. 특히 PII를 '나간 뒤'가 아니라 '나가기 전'에 가리는 이동은 CS 자동화처럼 개인정보가 흐르는 파이프라인의 기본값이 바뀌는 신호다.

## 관련 개념

- [[concepts/deepmind-agents-self-govern-cheaters]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## 참고 소스

- [에이전트 프레임워크 권한 조이기 — Claude Code 2.1.347·Agents SDK alpha 7·LangChain 1.7 (12-14~15)](raw/articles/2026-12-15-agent-framework-permission-tightening.md)
