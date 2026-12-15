---
title: "NVIDIA cuOpt 스킬 — 에이전트가 최적화 솔버를 발명하는 도메인 루프"
category: concepts
tags: [nvidia, cuopt, mip, claude-code, codex, skill, optimization]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-nvidia-cuopt-skill-agent-solvers.md"
related:
  - "[[concepts/superpowers-skills-plugin-evaluation]]"
  - "[[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]"
status: draft
confidence: low
---

# NVIDIA cuOpt 스킬 — 에이전트가 최적화 솔버를 발명하는 도메인 루프

## 쉽게 읽기

물건 배송 순서나 공장 생산 계획을 짜는 '최적 조합 찾기' 문제는 경우의 수가 너무 많아 사람이 다 못 따진다. NVIDIA가 AI 코딩 도우미에게 이 문제를 푸는 전용 작업 순서를 담은 안내서(스킬)를 줬더니, 도우미가 스스로 프로그램을 만들어 정답에 거의 닿는 해법을 찾아냈다. 안내 비용은 한 번에 몇만 원 수준이었다.

## 한줄 정의

cuopt-mip-algorithm-discovery — 코딩 에이전트(Claude Code·Codex)가 재구성·파라미터 조정·휴리스틱 작성을 반복해 재사용 가능한 MIP 솔버를 만들게 하는 NVIDIA의 스킬

## 핵심 내용

- carvalho2022 생산계획 벤치: 3시간·약 $32로 평균 최적해 간격 86.2% → 0.67% (held-out 기준).
- FrontierOR 16개 과제·64개 인스턴스: Claude Code 37/64 최적해, Codex 23/64. 과제당 $5~$50.
- 산출물은 일회성 답이 아니라 재사용 가능한 솔버 코드다.

## 왜 중요한가

[[concepts/superpowers-skills-plugin-evaluation]]는 일반 절차 스킬이 강한 모델에겐 세금일 수 있다고 했다. 이 사례의 스킬은 다르다 — 검증 가능한 도메인 루프(간격을 숫자로 잴 수 있는 문제)라서 에이전트의 탐색이 성과로 바뀐다. 스킬의 가치는 '절차를 적었는가'가 아니라 '성과를 잴 수 있는 루프인가'에서 갈린다는 가설을 준다. 물류·생산 최적화는 이커머스 운영에도 닿는다.

## 관련 개념

- [[concepts/superpowers-skills-plugin-evaluation]]
- [[concepts/mozilla-gpt-6-cyber-firefox-bug-hunt]]

## 참고 소스

- [NVIDIA cuOpt 스킬 — Claude Code와 Codex가 혼합정수계획 솔버를 직접 발명 (12-14)](raw/articles/2026-12-15-nvidia-cuopt-skill-agent-solvers.md)
