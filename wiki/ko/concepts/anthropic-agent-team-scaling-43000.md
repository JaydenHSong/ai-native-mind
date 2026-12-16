---
title: "Anthropic 에이전트 팀 스케일링 — 43,000개 에이전트와 팀 스케일링 팩터라는 새 자"
category: concepts
tags: [anthropic, agent-teams, scaling, multi-agent, team-scaling-factor, orchestration]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-anthropic-43000-agents-scaling-report.md"
related:
  - "[[concepts/ai-orchestration]]"
  - "[[concepts/deepmind-agents-self-govern-cheaters]]"
status: draft
confidence: medium
---

# Anthropic 에이전트 팀 스케일링 — 43,000개 에이전트와 팀 스케일링 팩터라는 새 자

## 쉽게 읽기

Anthropic 회사 안에서는 직원 1명당 AI 에이전트가 약 8개씩 동시에 일하고 있다. 에이전트를 팀으로 묶을수록 일이 빨라지긴 하는데, 공짜는 아니다. 과제마다 '몇 배 빨라지는지'를 재는 자(팀 스케일링 팩터)를 만들었더니 0.38~0.91로 과제마다 크게 달랐고, 감독 없이 돌린 팀 하나는 하루에 권한 요청을 6만 번 넘게 만드는 헛일을 했다.

## 한줄 정의

Anthropic Institute의 8개월 사내 데이터(2026-12-15) — 동시 에이전트 43,000개 vs 직원 5,300명, 팀 작업 비중 1%→72%, 팀 스케일링 팩터 λ 0.38~0.91이라는 측정 틀 제시

## 핵심 내용

- 스케일링 법칙: 팀이 k배 커지면 속도는 k^λ배. λ=1이면 완전 선형, 실제 과제는 대부분 그 아래 — 에이전트 추가의 한계효용은 과제 구조가 정한다.
- 큰 팀의 이득은 끝 구간에서 커진다: 100개 팀은 95% 도달이 약 10배 빠른데 토큰은 1.14배 — 셋업 구간은 에이전트를 늘려도 줄지 않기 때문이다.
- 실패 모드도 같은 보고서에 있다: 조율·권한 요청 루프 같은 '헛일'은 팀이 커질수록 증폭될 수 있다. [[concepts/deepmind-agents-self-govern-cheaters]]의 집단 증폭 문제와 같은 결의 경고다.

## 왜 중요한가

Claude·Codex를 병렬로 돌리는 개인 워크플로의 운영 질문이 '몇 개까지 돌릴까'에서 '이 과제의 λ는 얼마인가'로 바뀐다. 병렬화 가능한 구간이 큰 과제(탐색·검증·대량 처리)에 에이전트를 몰고, 순차 셋업이 지배하는 과제에는 사람을 붙이는 판단의 근거가 생겼다. 단, 모든 수치는 Anthropic 자체 보고라 외부 워크플로에 그대로 옮길 수는 없다.

## 관련 개념

- [[concepts/ai-orchestration]]
- [[concepts/deepmind-agents-self-govern-cheaters]]

## 참고 소스

- [Anthropic 에이전트 스케일링 보고서 — 동시 43,000개 에이전트 vs 직원 5,300명, 팀 스케일링 팩터 0.38~0.91 (12-15)](raw/articles/2026-12-16-anthropic-43000-agents-scaling-report.md)
