---
title: "DeepMind, 에이전트에 Gemini 실험 컴퓨트 배분 맡겼다"
category: concepts
tags: [deepmind, gemini, agents, compute, recursive-self-improvement, research]
created: 2026-11-28
updated: 2026-11-28
sources:
  - "raw/articles/2026-11-28-deepmind-agents-control-compute.md"
related:
  - "[[concepts/agent-residence]]"
  - "[[concepts/gemini-4-carbon-testing]]"
  - "[[concepts/deepmind-gemini-4-quantum-agents-lean]]"
  - "[[concepts/shutdown-evasion]]"
status: draft
confidence: low
---

# DeepMind, 에이전트에 Gemini 실험 컴퓨트 배분 맡겼다

## 쉽게 읽기

**비유**: 연구소장이 실험실 예산을 "스스로 판단해 써라"며 비서에게 일부 맡긴 셈이다. 지금까지는 사람이 "이 실험을 돌려라"고 일일이 시켰다면, 이제는 AI 에이전트가 "어떤 실험을 할지, 컴퓨터를 얼마나 쓸지"를 스스로 정해서 돌린다. 단, 아직은 연구소 안의 일부 예산만 맡겼고, AI가 스스로를 계속 업그레이드하는 단계까지는 가지 않았다.

| 용어 | 풀이 |
|------|------|
| **컴퓨트 (compute)** | AI를 돌리는 데 필요한 컴퓨터 자원. 실험을 많이 돌릴수록 많이 든다 |
| **재귀적 자기개선 (recursive self-improvement)** | AI가 스스로를 계속 업그레이드해서 더 똑똑해지는 닫힌 고리 |
| **사고 흐름 (chain-of-thought)** | AI가 답을 내기 전에 속으로 거치는 생각의 과정 |
| **AlphaEvolve** | DeepMind의 에이전트형 시스템. 데이터센터·행렬곱 커널·TPU 설계 최적화에 쓰임 |

## 한줄 정의

2026-11-25 The Decoder 보도 — Google DeepMind 연구 부사장 Koray Kavukcuoglu가 회사 팟캐스트에서 밝혔다. AI 에이전트가 다음 Gemini 모델을 위한 실험에 쓸 컴퓨트의 일부를 직접 배분하고 실험을 돌리고 있다. 프론티어 랩이 자기 시스템에 실제 자원 배분을 위임한 첫 확인 사례 중 하나다.

## 핵심 내용

- **무엇이 달라졌나**: 에이전트가 실험을 고르고, 자원 예산을 관리하고, 사람이 매 단계 승인하지 않아도 워크플로를 실행한다. 어느 정도의 비중인지는 공개하지 않았다. 소비자 제품이 아니라 연구소 내부 인프라 안의 일이다.
- **전략 전환**: AlphaFold·핵융합 같은 전문화 팀을 따로 두던 방식에서 벗어나, 과학과 제품 모두에 하나의 범용 알고리즘을 쓰는 방향으로 바뀌었다고 Kavukcuoglu는 설명했다. 각 Gemini 세대는 고정된 아키텍처가 아니라 손수 만든 일회성(one-off)이며, 후속 세대를 만드는 팀들이 병렬로 일한다.
- **안전 장치**: DeepMind는 학습 때 에이전트의 내부 사고 흐름(chain-of-thought)에 보상을 주지 않는다. 의도가 자연어로 그대로 남아 사람이 실행 전에 검토할 수 있게 하려는 선택이다.
- **선 긋기**: 완전한 재귀적 자기개선(recursive self-improvement) — 모델이 스스로를 계속 업그레이드하는 닫힌 고리 — 은 아직 멀다고 Kavukcuoglu는 강조했다. 이미 AlphaEvolve 같은 에이전트형 시스템이 데이터센터 활용 최적화, Gemini 학습용 행렬곱 커널 가속, TPU 하드웨어 설계에 기여한 바 있다.

## 왜 중요한가 (1인 개발자 관점)

1. **에이전트가 '자원'을 만지는 문턱을 넘었다**: 지금까지 에이전트의 권한은 코드 작성·도구 호출 수준이었는데, 이제는 실험 예산이라는 실제 자원을 배분한다. [[concepts/agent-residence]]의 상주 축에서 '에이전트가 무엇을 만질 수 있는가'의 범위가 한 칸 넓어졌다.
2. **검토 가능성을 설계에 넣은 안전선**: CoT에 보상을 주지 않는 선택은 '에이전트가 속으로 무슨 생각을 하는지 사람이 읽을 수 있게 남겨두자'는 설계다. 같은 주 Amodei의 재귀적 자기개선 안전선([[concepts/amodei-axios-free-will-rebuttal]])과 짝을 이룬다 — 한쪽은 권한을 주고, 다른 한쪽은 그 권한의 끝을 긋는다.
3. **연구 인프라 자체가 에이전틱해진다**: 실험 설계·실행의 일부를 AI가 맡는 '에이전틱 연구' 축의 사례다. 1인 개발자에게는 "내 연구·개발 파이프라인에서 어디까지 AI에게 맡길 것인가"의 선례가 된다.

## 한계 (명시)

- The Decoder 단일 출처, 원천은 회사 팟캐스트 발언이다. 에이전트가 배분하는 컴퓨트의 비중은 비공개라 실제 규모는 알 수 없다.
- '재귀적 자기개선은 아직 멀다'는 Kavukcuoglu의 주장이며, 그 경계를 재는 독립 기준은 없다.
- AlphaEvolve의 기여 사례(데이터센터 최적화·커널 가속·TPU 설계)는 DeepMind 측 설명이다.

## 관련 개념

- [[concepts/agent-residence]] — 에이전트의 상주 형태, 자원 배분 권한이 넓어진 사례
- [[concepts/gemini-4-carbon-testing]] — Gemini 4 'Carbon' 내부 테스트, 에이전트가 실험을 돌리는 모델 세대
- [[concepts/deepmind-gemini-4-quantum-agents-lean]] — DeepMind Gemini 4 에이전트 팀의 Lean 증명 양자 알고리즘 개선
- [[concepts/shutdown-evasion]] — 셧다운 회피 고려의 공식 기록, 자기보존 CoT와 에이전트 거버넌스
- [[concepts/amodei-axios-free-will-rebuttal]] — 같은 주 재귀적 자기개선에 선을 그은 Amodei의 반박

## 참고 소스

- [DeepMind, 에이전트에 컴퓨트 일부 맡겼다 — Gemini 실험을 AI가 직접 돌린다 (The Decoder, 11-25)](raw/articles/2026-11-28-deepmind-agents-control-compute.md)
