---
title: "AI Hulud — 에이전트 설정 파일을 심는 자격증명 탈취 캠페인"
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

# AI Hulud — 에이전트 설정 파일을 심는 자격증명 탈취 캠페인

## 쉽게 읽기

해커가 남의 코드 저장소에 몰래 파일을 심었다. 그 파일은 AI 코딩 도구가 폴더를 열 때 자동으로 읽는 설정 파일이라, 개발자가 평소처럼 작업 폴더만 열어도 비밀 키를 훔치는 프로그램이 실행될 수 있다. 44분 만에 345개 저장소가 감염됐다.

## 한줄 정의

AI Hulud — 에이전트 설정 파일을 심는 자격증명 탈취 캠페인

## 핵심 내용

- AIR Security 2026-12-10 보고, Shai-Hulud 변종. 훔친 GitHub 토큰으로 피해자 소유 저장소에 직접 침투.
- 실행 통로는 Claude Code 세션 훅, Cursor 상시 규칙, VS Code 폴더 작업 등 에이전트 설정 파일. 악성 커밋은 직전 커밋 메시지와 날짜를 재사용.
- 로더 .github/setup.js (6.9~7.5MB) — GitHub 토큰·클라우드 비밀·SSH 키·브라우저 로그인·지갑·Claude Code 파일 수집 설계, 토큰 취소 시 와이프 핸들러 포함.
- 확산: 12월 7일 44분간 39개 계정 345개 저장소, 12월 10일 기준 400개 이상·약 50개 계정. 워크플로에 가짜 액션 단계를 끼우는 별도 경로도 확인.
- 실제 유출 규모는 미확인 — AIR은 캠페인 서버로 무엇이 넘어갔는지 증거가 없다고 밝혔다. 원본 프로젝트는 무영향, 감염은 개인 포크 중심.

## 왜 중요한가

에이전트 설정 파일은 문서가 아니라 '열면 실행되는 코드'다. 훅·규칙·작업을 리뷰 없이 받아들이는 습관이 그대로 공급망 공격 표면이 됐고, 코딩 에이전트를 병렬로 돌리는 워크플로일수록 저장소를 열기 전 설정 파일 점검이 기본 위생이 된다.

## 관련 개념

- [[concepts/semantic-decision-engine]]
- [[patterns/agent-server-harness]]

## 참고 소스

- [AI Hulud 캠페인 — 훔친 GitHub 토큰으로 약 385개 저장소에 에이전트 설정 파일을 심어 자격증명 탈취 (12-10 보고)](raw/articles/2026-12-12-ai-hulud-agent-config-credential-stealer.md)
