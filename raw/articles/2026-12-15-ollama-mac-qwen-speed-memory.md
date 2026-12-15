---
title: "Ollama Mac 업데이트 — Qwen MoE 최대 15% 가속, 다음 버전은 Qwen4 메모리 약 1/3 절감 (12-14~15)"
source_url: "https://ravilution.ai/gazette/topics/local-open-models"
source_type: "news"
authors: ["ai-gazette", "ollama"]
published: 2026-12-15
fetched: 2026-12-15
tags: [ollama, qwen4, metal, mac, m5-max, local-inference, memory]
status: raw
---

# Ollama Mac 업데이트 — Qwen MoE 최대 15% 가속, 다음 버전은 Qwen4 메모리 약 1/3 절감 (12-14~15)

AI Gazette 12월 14~15일자에 따르면 Ollama의 Mac 지원이 두 갈래로 개선된다 — 이미 병합된 Metal 커널 가속과, 릴리스 후보(RC)에 들어간 메모리 절감이다.

## 내용

- **MoE 가속 (병합됨)**: Qwen 계열 MoE 모델의 전문가 라우팅 단계를 더 적은 결합 단계로 처리하는 새 Metal 커널이 Mac 러너에 병합됐다. 커널이 거절하면 기존 경로로 폴백한다. Ollama 자체 벤치에서 M5 Max 기준 채팅·코딩·긴 프롬프트 응답이 최대 15% 빨라졌다고 한다. 같은 릴리스에 NVIDIA Nemotron Bolt 모델 지원도 추가된다.
- **메모리 절감 (RC)**: 다음 릴리스 후보는 Qwen4 등의 가중치 일부를 전체를 메모리에 매핑하는 대신 작은 캐시를 통해 디스크에서 읽어, 중간 크기 Qwen4 모델의 피크 메모리를 속도는 그대로 두고 약 1/3 줄인다. Mac용 Inkling 2 Small 지원도 추가된다.
- **실무 의미**: 메모리 절감분만큼 다른 앱과 함께 띄우거나, 한 단계 큰 모델을 같은 장비에 올릴 여지가 생긴다. 128GB 통합 메모리 장비에서는 '되는가'보다 '동시에 몇 개를 띄우는가'의 문제로 직결된다.

## 맥락

- 12월 13일 [[concepts/basalt-qwen-16gb-consumer-gpu]](16GB GPU 오프로딩)와 같은 흐름 — 모델 자체보다 '주어진 메모리에서 얼마나 굴리는가'를 다투는 실행층 경쟁이 Mac 쪽에서도 커널·캐시 수준으로 내려왔다.
- [[concepts/thinking-machines-inkling-2-mini-base]]의 Inkling 계열이 Ollama Mac 라인업에 들어오는 것도 로컬 선택지 확대 신호.

## 주의점

- 속도 수치는 Ollama 자체 벤치 기준이며 RC의 메모리 절감은 정식 릴리스 전 수치다. 모델·양자화 조건에 따라 달라질 수 있다.
