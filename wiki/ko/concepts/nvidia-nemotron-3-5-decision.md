---
title: "Nemotron 3.5 Decision — 내려받아 돌리는 결정 모델, 8.49B·18ms·OpenMDW 1.1"
category: concepts
tags: [nemotron, nvidia, decision-model, open-weights, openmdw, local-inference]
created: 2026-12-16
updated: 2026-12-16
sources:
  - "raw/articles/2026-12-16-nvidia-nemotron-3-5-decision.md"
related:
  - "[[concepts/cloudflare-clef-2-open-weight-decision-model]]"
  - "[[concepts/google-gemini-decision-2]]"
  - "[[concepts/semantic-decision-engine]]"
status: draft
confidence: medium
---

# Nemotron 3.5 Decision — 내려받아 돌리는 결정 모델, 8.49B·18ms·OpenMDW 1.1

## 쉽게 읽기

채점 전용 AI를 **내 컴퓨터에 내려받아** 돌리는 버전이다. NVIDIA가 가중치를 공개해서, 반복되는 판단(승인할까 말까, 어느 쪽으로 보낼까)을 인터넷 API에 묻지 않고 내 그래픽카드에서 18밀리초 만에 끝낼 수 있다. 단, 글과 데이터만 읽고 사진·영상은 못 본다.

## 한줄 정의

NVIDIA의 첫 결정 모델(2026-12-15) — 8.49B 오픈웨이트(Mistral 기반, 128K), 텍스트·JSON 입력에 선택지별 확률 반환, OpenMDW 1.1 라이선스, RTX PRO 6000 기준 중앙값 18ms 주장

## 핵심 내용

- NVFP4(권장)·BF16 체크포인트를 Hugging Face에서 받고 vLLM·SGLang·llama.cpp로 로컬 실행하거나 NIM·클라우드에도 올릴 수 있다. 자체 데이터 후훈련 허용.
- 정확도 축에서는 Gemini Decision 2(Decision Index 79)에 못 미친다(66 보도) — 트레이드오프는 '내 하드웨어에서, 내 데이터로, 건당 한계비용 거의 0'이다.
- 반환 신뢰도가 보정된 확률이 아니라는 경고를 NVIDIA 스스로 단다 — 임계값 설계는 별도 보정이 필요하다.

## 왜 중요한가

[[concepts/cloudflare-clef-2-open-weight-decision-model]]에 이어 오픈웨이트 결정 모델이 사흘 만에 또 나왔다. 판정 층의 로컬화가 특정 회사의 실험이 아니라 하드웨어 진영의 표준 전략이 됐다는 신호이며, 라이선스가 OpenMDW 1.1로 상업 사용을 허용하는 점은 매출 규모가 큰 회사에서도 내부 판정 용도로 검토할 수 있는 조건이다(모델 서비스 재판매 조건은 별도 확인 필요).

## 관련 개념

- [[concepts/cloudflare-clef-2-open-weight-decision-model]]
- [[concepts/google-gemini-decision-2]]
- [[concepts/semantic-decision-engine]]

## 참고 소스

- [NVIDIA Nemotron 3.5 Decision — 내려받아 돌리는 첫 결정 모델, 8.49B·18ms·OpenMDW 1.1 (12-15)](raw/articles/2026-12-16-nvidia-nemotron-3-5-decision.md)
