---
title: "Superpowers 스킬 플러그인 독립 평가 — 프론티어 코딩 에이전트를 더 나쁘게, 이슈당 비용은 약 3배로 (12-12)"
source_url: "https://blog.thinxai.net/posts/ai-news-briefing-2026-12-14/"
source_type: "news"
authors: ["thinx-tank"]
published: 2026-12-12
fetched: 2026-12-14
tags: [superpowers, skills, codex, coding-agent, evaluation, harness]
status: raw
---

# Superpowers 스킬 플러그인 독립 평가 — 프론티어 코딩 에이전트를 더 나쁘게, 이슈당 비용은 약 3배로 (12-12)

12월 12일 공개된 독립 평가가 코딩 에이전트용 인기 스킬 플러그인 Superpowers(절차가 무거운 작업 규칙 팩)를 Codex에서 실측했다. 결론은 모델 등급에 따라 정반대였다.

## 내용

- **실험 설계**: 실제 이슈 42개를 Codex에서 모델 3종으로, Superpowers 플러그인 유/무 조건으로 비교했다.
- **최강 모델**: 해결률 65.5% → 54.8%로 하락. 이슈당 중앙값 추정 비용 $0.75 → $2.19 (약 2.9배). 실행 시간도 늘었다.
- **중간 모델**: 해결률이 소폭 하락했다.
- **최소 모델**: 해결률 27.4% → 34.5%로 오히려 개선됐다.
- **해석**: 절차적 비계(scaffolding)는 약한 모델의 계획 부족을 메우지만, 이미 스스로 계획하는 프론티어 모델에는 토큰·시간·판단력 면에서 세금으로 작용한다. 스킬 팩은 '특정 모델의 약점에 대한 베팅'이며 모델이 업그레이드될 때마다 만료된다.

## 맥락

- 이 위키가 정리해 온 [[tools/superpowers]]와 [[comparisons/claude-code-plugins]]에 대한 첫 정량 반증이다. 스킬/하네스를 모델 핀(pin)과 함께 버전 관리하고, 승계 전에 작은 홀드아웃 테스트셋으로 재측정해야 한다는 운영 규칙으로 연결된다.
- [[concepts/harness-engineering]]의 핵심 질문 — 하네스의 어느 부분이 모델 능력과 중복되는가 — 를 수치로 보여준 사례다.

## 주의점

- 이슈 42개·Codex 단일 환경의 평가로 표본이 작고, 비용은 추정 중앙값이다. Claude Code 환경에서의 재현 여부는 미확인. 본 정리는 Thinx-Tank 브리핑의 2차 요약 기준이다.
