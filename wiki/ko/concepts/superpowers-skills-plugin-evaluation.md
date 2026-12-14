---
title: "Superpowers 평가 — 스킬 팩은 모델의 약점에 대한 베팅이고, 모델이 바뀌면 만료된다"
category: concepts
tags: [superpowers, skills, codex, coding-agent, evaluation, harness]
created: 2026-12-14
updated: 2026-12-14
sources:
  - "raw/articles/2026-12-14-superpowers-skills-plugin-evaluation.md"
related:
  - "[[tools/superpowers]]"
  - "[[comparisons/claude-code-plugins]]"
  - "[[concepts/harness-engineering]]"
status: draft
confidence: low
---

# Superpowers 평가 — 스킬 팩은 모델의 약점에 대한 베팅이고, 모델이 바뀌면 만료된다

## 쉽게 읽기

일 잘하는 사람에게 초보자용 두꺼운 매뉴얼을 억지로 따르게 하면 어떻게 될까. 코딩 AI에게 절차 규칙 팩(Superpowers)을 씌워 실측했더니 가장 강한 모델은 실력이 떨어지고 돈이 3배 가까이 들었고, 가장 약한 모델은 오히려 잘해졌다. 규칙 팩은 약한 모델의 빈틈을 메우는 물건이라, 모델이 세지면 세금이 된다.

## 한줄 정의

Superpowers 평가 — 실제 이슈 42개 실측에서 절차형 스킬 팩이 최강 모델의 해결률을 65.5%에서 54.8%로 낮추고 이슈당 비용을 $0.75에서 $2.19로 올린 반면, 최소 모델은 27.4%에서 34.5%로 개선된 독립 평가

## 핵심 내용

- 환경: Codex, 실제 이슈 42개, 모델 3종, 플러그인 유/무 비교 (2026-12-12 공개).
- 최강 모델: 해결률 −10.7%p, 이슈당 중앙값 비용 약 2.9배, 실행 시간 증가. 중간 모델: 소폭 하락. 최소 모델: +7.1%p 개선.
- 패턴 해석: 절차적 비계는 약한 모델의 계획 부족을 보완하고, 이미 계획하는 프론티어 모델에는 토큰·시간·판단력의 세금으로 작용한다.

## 왜 중요한가

훈이 매일 쓰는 스킬·하네스 운영에 직접 닿는 수치다. 운영 규칙으로 번역하면: (1) 스킬 팩은 모델 핀과 함께 버전 관리한다, (2) 모델 업그레이드 때마다 작은 홀드아웃 이슈 셋으로 해결률과 이슈당 비용을 재측정한다, (3) 더 이상 값을 못 하는 절차는 버린다. 위키의 [[tools/superpowers]] 긍정 정리와 충돌하는 첫 정량 반증이라 플래그한다 — 단 표본 42개·Codex 단일 환경·2차 요약 기준이라 confidence는 low이며, Claude Code 환경 재현이 후속 과제다.

## 관련 개념

- [[tools/superpowers]]
- [[comparisons/claude-code-plugins]]
- [[concepts/harness-engineering]]

## 참고 소스

- [Superpowers 스킬 플러그인 독립 평가 — 프론티어 코딩 에이전트를 더 나쁘게, 이슈당 비용은 약 3배로](raw/articles/2026-12-14-superpowers-skills-plugin-evaluation.md)
