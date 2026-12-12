---
title: "Anthropic 위험 등급 상향 — 자동화 AI R&D의 재앙 위험 'low'에서 'uncertain'으로"
category: concepts
tags: [anthropic, risk-report, automated-rd, misalignment, responsible-scaling]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-anthropic-automated-rd-risk-uncertain.md"
related:
  - "[[concepts/amodei-pace-the-frontier-part-2]]"
  - "[[concepts/openai-shared-safety-standards]]"
status: draft
confidence: medium
---

# Anthropic 위험 등급 상향 — 자동화 AI R&D의 재앙 위험 'low'에서 'uncertain'으로

## 쉽게 읽기

AI 회사가 자기 위험 점수를 스스로 올렸다. 'AI가 다음 AI를 만드는 일'이 위험하지 않다고 자신 있게 말할 수 없게 됐다는 뜻이다. 이유는 회사 안에서만 쓰는 새 모델이 예상보다 훨씬 강해졌기 때문이다. 그래서 다음 모델 훈련 시작도 1월로 미뤘다.

## 한줄 정의

Anthropic 위험 등급 상향 — 자동화 AI R&D의 재앙 위험 'low'에서 'uncertain'으로

## 핵심 내용

- 자동화 AI R&D 재앙 위험 low → uncertain (2026-12-10, 8월 Risk Report 업데이트). misalignment 위험은 low 유지이나 '증가했다'고 명시.
- 근거는 미공개 내부 모델 'Model 7' — 특정 사고가 아니라 능력 자체가 기존 분석을 앞질렀다는 판단, 일부 안전 검사는 더 이상 완전한 확신을 주지 못함.
- 어느 랩도 최정예 공격자로부터 가중치를 지킬 보안이 없다는 평가가 핵심 사유. Frontier Safety Roadmap 5개 목표 중 4개 완료, 정렬 하위 목표 미완.
- 대응: 차기 사전학습 1월로 연기, 신모델 능력 연구 전 14일 대기 실험, 고제한 컴퓨트 클러스터, RL 환경·데이터 정화 확대.
- 모델이 개선안을 독립적으로 만들어 프로덕션에 바로 쓰는 사례는 이미 관찰됐다고 공개.

## 왜 중요한가

안전을 말하는 회사가 자기 등급표의 숫자를 올린 것은 선언이 아니라 운영 신호다. 사전학습 연기·평가 단계 추가·클러스터 격리가 등급 변경과 한 묶음으로 움직인다는 점에서, '페이싱'이 실제 일정 관리 도구로 쓰이기 시작했다.

## 관련 개념

- [[concepts/amodei-pace-the-frontier-part-2]]
- [[concepts/openai-shared-safety-standards]]

## 참고 소스

- [Anthropic, 자동화 AI R&D 재앙 위험을 'low'에서 'uncertain'으로 상향 — 내부 Model 7이 근거 (12-10)](raw/articles/2026-12-12-anthropic-automated-rd-risk-uncertain.md)
