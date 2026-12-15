---
title: "Ollama Mac — Qwen MoE 15% 가속과 메모리 1/3 절감, 실행층 경쟁이 커널로"
category: concepts
tags: [ollama, qwen4, metal, mac, m5-max, local-inference, memory]
created: 2026-12-15
updated: 2026-12-15
sources:
  - "raw/articles/2026-12-15-ollama-mac-qwen-speed-memory.md"
related:
  - "[[concepts/basalt-qwen-16gb-consumer-gpu]]"
  - "[[concepts/thinking-machines-inkling-2-mini-base]]"
status: draft
confidence: medium
---

# Ollama Mac — Qwen MoE 15% 가속과 메모리 1/3 절감, 실행층 경쟁이 커널로

## 쉽게 읽기

Mac에서 AI를 돌리는 프로그램(Ollama)이 두 가지로 좋아진다. Qwen이라는 모델을 최대 15% 빠르게 돌리고, 다음 버전에서는 메모리를 약 3분의 1 덜 써서 같은 컴퓨터에 다른 앱과 함께 띄우거나 더 큰 모델을 올릴 수 있게 된다.

## 한줄 정의

Ollama Mac 러너 개선 — Qwen MoE 전문가 라우팅용 새 Metal 커널 병합(M5 Max 자체 벤치 최대 15% 가속)과 RC의 디스크 캐시 기반 피크 메모리 약 1/3 절감, Inkling 2 Small·Nemotron Bolt 지원 추가

## 핵심 내용

- 새 Metal 커널은 전문가 라우팅을 결합 단계로 처리하고, 거절 시 기존 경로로 폴백 — 안전하게 끼워 넣는 방식.
- RC는 가중치 일부를 작은 캐시로 디스크에서 읽어 피크 메모리를 속도 유지한 채 약 1/3 절감.
- 실무 의미는 '되는가'가 아니라 '동시에 몇 개를 띄우는가' — 128GB 통합 메모리 장비에서 병렬 에이전트·로컬 모델 동시 상주의 여유로 직결된다.

## 왜 중요한가

[[concepts/basalt-qwen-16gb-consumer-gpu]]와 같은 실행층 경쟁이 Mac에서는 커널·캐시 수준에서 벌어지고 있다. 모델 출시가 없어도 일상 업데이트만으로 로컬 실행의 경제성이 계속 좋아지는 구간이며, 로컬 에이전트 스택의 기본값(Ollama 버전)을 최신으로 유지할 이유가 된다.

## 관련 개념

- [[concepts/basalt-qwen-16gb-consumer-gpu]]
- [[concepts/thinking-machines-inkling-2-mini-base]]

## 참고 소스

- [Ollama Mac 업데이트 — Qwen MoE 최대 15% 가속, 다음 버전은 Qwen4 메모리 약 1/3 절감 (12-14~15)](raw/articles/2026-12-15-ollama-mac-qwen-speed-memory.md)
