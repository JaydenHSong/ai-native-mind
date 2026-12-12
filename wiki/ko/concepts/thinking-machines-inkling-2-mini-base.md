---
title: "Inkling 2 Mini Base — 후훈련 전 베이스 체크포인트를 여는 오픈웨이트"
category: concepts
tags: [thinking-machines, inkling, open-weights, apache-2-0, moe, base-model]
created: 2026-12-12
updated: 2026-12-12
sources:
  - "raw/articles/2026-12-12-thinking-machines-inkling-2-mini-base.md"
related:
  - "[[concepts/reflection-open-weight]]"
  - "[[concepts/meta-muse-spark-open]]"
status: draft
confidence: medium
---

# Inkling 2 Mini Base — 후훈련 전 베이스 체크포인트를 여는 오픈웨이트

## 쉽게 읽기

말 잘하는 완성품 AI가 아니라, 아직 아무것도 가르치기 전의 '원재료' AI를 공개했다. 연구자들이 자기 방식대로 가르쳐 볼 수 있게 하려는 것이다. 크기는 약 20GB로, 좋은 그래픽카드 한 장이면 내 컴퓨터에서도 돌릴 수 있다.

## 한줄 정의

Inkling 2 Mini Base — 후훈련 전 베이스 체크포인트를 여는 오픈웨이트

## 핵심 내용

- 2026-12-11 Hugging Face와 Tinker에 Apache 2.0 공개. Inkling 2 Mini의 후훈련 전 베이스 — SFT·채팅 형식·거부 가드레일 없음.
- 텍스트+이미지 입력, 512K 토큰 컨텍스트. 목적은 커스텀 페르소나·중간훈련(midtraining) 레시피·RL·정렬 연구의 출발점 제공.
- 루프 MoE: 24층 중 중간 12층이 3회 루프해 유효 48층 적용, 128개 전문가 중 8개 라우팅, 활성 3.4B(단일 패스)~5.4B(전체 루프) / 전체 26.4B.
- 체크포인트 약 20GB (NVFP4·MXFP8 혼합) — DGX Spark 1대 또는 32GB+ VRAM에서 vLLM·SGLang·Transformers 서빙, LoRA 지원. MLX 경로는 미확인.

## 왜 중요한가

오픈웨이트 경쟁이 '다듬어진 챗봇 배포'에서 '훈련의 출발점을 공유하는 것'으로 확장됐다. 베이스를 열면 정렬·중간훈련 연구의 재현 가능성이 달라지고, 20GB급 크기는 로컬 실험의 문턱도 낮춘다.

## 관련 개념

- [[concepts/reflection-open-weight]]
- [[concepts/meta-muse-spark-open]]

## 참고 소스

- [Thinking Machines Lab Inkling 2 Mini Base 오픈소스 — 26.4B 루프 MoE 베이스 체크포인트, 512K 컨텍스트·Apache 2.0 (12-11)](raw/articles/2026-12-12-thinking-machines-inkling-2-mini-base.md)
