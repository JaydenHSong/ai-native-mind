---
title: "PSIVal — 개인 에이전트의 장기전 성적표, 최고 통과율 27.6%"
category: concepts
tags: [meta, psival, personal-agent, benchmark, long-horizon]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-meta-psival-personal-agent-benchmark.md"
related:
  - "[[concepts/anthropic-claude-duet-ga]]"
  - "[[concepts/persistent-agent]]"
  - "[[concepts/llm-evaluation]]"
status: draft
confidence: medium
---

# PSIVal — 개인 에이전트의 장기전 성적표, 최고 통과율 27.6%

## 쉽게 읽기

개인 비서 AI에게 몇 달짜리 심부름을 통째로 맡겨 보는 시험이다. 일정은 계속 바뀌고 사람들은 제각각 움직인다. 가장 좋은 AI도 100번 중 28번만 성공했고, 같은 일을 다섯 번 시켜 다섯 번 다 성공한 경우는 5번뿐이었다. 못하는 이유는 계산이 아니라 '판단'이었다.

## 한줄 정의

PSIVal — 개인 에이전트의 장기전 성적표, 최고 통과율 27.6%

## 핵심 내용

- 37개 시나리오가 시뮬레이션된 몇 주~몇 달에 걸쳐 전개 — 가족·건강·주거·재정·상거래, 독립 행위자와 에이전트가 못 보는 상호작용 포함.
- 최고 Muse Wonder Full 통과율 27.6% (롤아웃당 $23), 5회 전부 통과 시나리오 5.4%. Wonder 17.8%, Spark 1.3 16.8%, Ember 1.1 10.9%에 $0.25.
- 실패는 사실·계산이 아닌 판단 — 동의 전 행동, 후속 조치 누락. 256K 컨텍스트에서도 롤아웃당 평균 1~4회·최장 38회 압축 발생.
- 채점은 완료 여부 + 행동의 질: 사생활 보호, 불필요한 반복 질문 감점까지 포함.
- 공개 리더보드 없는 Meta 내부 평가, 자사 모델만 측정. 실세계 신뢰성을 입증하지 않는다고 회사 스스로 명시.

## 왜 중요한가

상시·능동형 에이전트를 파는 시대에, 단발 과제 점수가 아니라 '몇 달을 맡길 수 있나'를 재는 자가 나왔다. 27.6%는 개인 에이전트의 현재 위치를 가장 정직하게 보여 주는 숫자이며, 병목이 기억 용량이 아니라 판단과 후속 조치임을 보여 준다.

## 관련 개념

- [[concepts/anthropic-claude-duet-ga]]
- [[concepts/persistent-agent]]
- [[concepts/llm-evaluation]]

## 참고 소스

- [Meta PSIVal — 수개월짜리 인생 시뮬레이션에서 최고 개인 에이전트 통과율 27.6% (12-11)](raw/articles/2026-12-12-meta-psival-personal-agent-benchmark.md)
