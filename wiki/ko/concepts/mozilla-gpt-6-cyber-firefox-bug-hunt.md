---
title: "Mozilla GPT-6 Cyber 버그 사냥 — 충돌 재현과 2차 검증이 에이전트 보안 작업의 관문"
category: concepts
tags: [mozilla, firefox, gpt-6-cyber, codex-sdk, security, agent-verification]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-mozilla-gpt-6-cyber-firefox-bug-hunt.md"
related:
  - "[[concepts/assay-harness-evolution-testing]]"
  - "[[patterns/ai-code-review]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: low
---

# Mozilla GPT-6 Cyber 버그 사냥 — 충돌 재현과 2차 검증이 에이전트 보안 작업의 관문

## 쉽게 읽기

AI에게 큰 프로그램의 보안 구멍을 찾게 했더니 3주 만에 146개를 찾아냈다. 비결은 실력만이 아니다. "찾았다"고 말만 해서는 인정하지 않고, 실제로 프로그램을 멈추게(충돌) 만드는 시험을 통과해야 하고, 다른 AI가 한 번 더 검사해야 하며, 마지막에는 사람 엔지니어 둘이 확인해야 점수가 된다.

## 한줄 정의

Mozilla GPT-6 Cyber 버그 사냥 — 충돌 재현 테스트와 2차 에이전트 검증을 관문으로 세운 에이전트 보안 감사 워크플로가 Firefox에서 버그 146개(high 17개)를 찾은 사례

## 핵심 내용

- Codex SDK + 얇은 Python 래퍼로 코드 스캔·커밋 스캔·패턴 검색을 수행하고, 대상마다 전용 VM에서 에이전트가 퍼징 도구와 함께 작업한다.
- 발견 인정 조건은 실제 충돌 테스트 케이스다. 2차 에이전트가 유효성·조작 여부(충돌을 만들려고 코드를 바꿨는지)·심각도를 점검하고, 패치 초안까지 자동 생성된다.
- 병합 전에는 사람 엔지니어 2단계 리뷰가 남는다. 2023년 high 버그 파생 표적 198개 변형 스캔에서 새 버그 14개(high 3개)가 더 나왔다.

## 왜 중요한가

에이전트 산출물의 병목은 '생성'이 아니라 '검증'이라는 점을 실전 수치로 보여준다. 재현 가능한 증거(충돌 테스트)를 요구하는 순간 오탐 비용이 무너지고, 대규모로 공격받는 코드베이스의 유지 경제학이 바뀐다. 훈의 병렬 에이전트 운영에도 같은 원칙이 적용된다 — 에이전트 보고는 재현·교차검증 전까지 '리드(lead)'일 뿐이다. 단, 수치는 2차 보도 기준이라 confidence는 low로 둔다.

## 관련 개념

- [[concepts/assay-harness-evolution-testing]]
- [[patterns/ai-code-review]]
- [[concepts/llm-evaluation]]

## 참고 소스

- [Mozilla, GPT-6 Cyber 에이전트 워크플로로 Firefox 버그 146개 발견](raw/articles/2026-12-14-mozilla-gpt-6-cyber-firefox-bug-hunt.md)
