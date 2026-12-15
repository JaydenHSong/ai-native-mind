---
title: "NVIDIA cuOpt 스킬 — Claude Code와 Codex가 혼합정수계획 솔버를 직접 발명 (12-14)"
source_url: "https://vibecoding.inc/articles/nvidia-cuopt-skill-lets-claude-code-and-codex-invent-solvers"
source_type: "news"
authors: ["nvidia", "vibecoding"]
published: 2026-12-14
fetched: 2026-12-15
tags: [nvidia, cuopt, mip, claude-code, codex, skill, optimization, frontieror]
status: raw
---

# NVIDIA cuOpt 스킬 — Claude Code와 Codex가 혼합정수계획 솔버를 직접 발명 (12-14)

12월 14일 NVIDIA가 개발자 블로그를 통해 cuopt-mip-algorithm-discovery 스킬을 공개했다. Claude Code와 Codex 같은 코딩 에이전트가 구조화된 연구 루프를 따라 혼합정수계획(MIP, 경우의 수가 폭발하는 최적화 문제) 솔버를 스스로 만들고 검증하게 하는 스킬이다.

## 내용

- **하는 일**: 문제 재구성(reformulation) 시도, 솔버 파라미터 조정, 맞춤형 휴리스틱 코드 작성을 반복하는 연구 워크플로를 에이전트에게 안내한다.
- **생산계획 벤치 결과**: carvalho2022 벤치에서 한 에이전트가 3시간 연구 예산, API 비용 약 $32로 평균 최적해 간격(optimality gap)을 86.2%에서 0.67%로 줄였다(held-out 인스턴스 기준).
- **FrontierOR 비교**: 16개 과제·64개 held-out 인스턴스에서 Claude Code는 64개 중 37개에서 최적해 도달, Codex는 23개. 과제당 API 비용은 $5~$50 범위.
- **지원 에이전트**: Claude Code, Codex, GPT 모델(GPT-6.2 Astra max 포함)이 명시됐다.

## 맥락

- 어제 다룬 [[concepts/superpowers-skills-plugin-evaluation]] 평가가 "스킬 팩은 모델의 약점에 대한 베팅"이라고 했는데, 이 사례는 반대편 그림이다 — 도메인 절차를 스킬로 고정하면 에이전트가 범용 코딩을 넘어 전문 연구 산출물(재사용 가능한 솔버)을 만든다. 차이는 스킬이 '일반 절차'가 아니라 '검증 가능한 도메인 루프'라는 점으로 보인다.
- 물류·생산계획 같은 최적화는 Spigen 같은 이커머스 운영에도 닿는 영역이라, 에이전트 활용 범위가 코드에서 운영 문제로 넓어지는 신호다.

## 주의점

- NVIDIA 공식 블로그를 인용한 2차 정리(vibecoding.inc) 기준이며, 벤치 수치는 NVIDIA 발표 수치다. 독립 재현은 아직 없다.
