---
title: "DeepMind, 에이전트에 컴퓨트 일부 맡겼다 — Gemini 실험을 AI가 직접 돌린다 (11-25)"
source_url: "https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/"
source_type: "news"
authors: ["the-decoder"]
published: 2026-11-25
fetched: 2026-11-28
tags: [google, deepmind, gemini, agents, compute, recursive-self-improvement, research]
status: raw
---

# DeepMind, 에이전트에 컴퓨트 일부 맡겼다 — Gemini 실험을 AI가 직접 돌린다 (11-25)

> Google DeepMind 연구 부사장 Koray Kavukcuoglu가 회사 팟캐스트에서 밝혔다. AI 에이전트가 다음 Gemini 모델을 위한 실험에 쓸 컴퓨트의 일부를 직접 배분하고 실험을 돌리고 있다. The Decoder가 11월 25일 보도했다.

## 내용

- **무엇이 달라졌나**: 에이전트가 실험을 고르고, 자원 예산을 관리하고, 사람이 매 단계 승인하지 않아도 워크플로를 실행한다. 어느 정도의 비중인지는 공개하지 않았다. 소비자 제품이 아니라 연구소 내부 인프라 안의 일이다.
- **전략 전환**: AlphaFold·핵융합 같은 전문화 팀을 따로 두던 방식에서 벗어나, 과학과 제품 모두에 하나의 범용 알고리즘을 쓰는 방향으로 바뀌었다고 Kavukcuoglu는 설명했다. 각 Gemini 세대는 고정된 아키텍처가 아니라 손수 만든 일회성(one-off)이며, 후속 세대를 만드는 팀들이 병렬로 일한다.
- **안전 장치**: DeepMind는 학습 때 에이전트의 내부 사고 흐름(chain-of-thought)에 보상을 주지 않는다. 의도가 자연어로 그대로 남아 사람이 실행 전에 검토할 수 있게 하려는 선택이다.
- **선 긋기**: 완전한 재귀적 자기개선(recursive self-improvement) — 모델이 스스로를 계속 업그레이드하는 닫힌 고리 — 은 아직 멀다고 Kavukcuoglu는 강조했다. 이미 AlphaEvolve 같은 에이전트형 시스템이 데이터센터 활용 최적화, Gemini 학습용 행렬곱 커널 가속, TPU 하드웨어 설계에 기여한 바 있다.
- **맥락**: 프론티어 랩이 자기 시스템에 실제 자원 배분을 위임한 첫 확인 사례 중 하나다.

## 맥락

- 에이전트 연구 인프라의 문턱을 넘은 사례: 실험 설계·실행의 일부를 AI가 맡는 '에이전틱 연구' 축
- 재귀적 자기개선과의 경계, CoT 비보상이라는 검토 가능성 설계가 위키의 에이전트 거버넌스·안전 페이지와 연결됨