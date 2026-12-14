---
title: "Aleph Alpha Bienenelfe-Mini — 11.9B MoE·활성 0.65B, GGUF 8GB로 노트북에서 도는 Apache 2.0 오픈웨이트 (12-12)"
source_url: "https://theworldofai.org/ai-news/cb5be202/"
source_type: "news"
authors: ["aleph-alpha", "marktechpost"]
published: 2026-12-12
fetched: 2026-12-14
tags: [aleph-alpha, bienenelfe-mini, moe, open-weights, apache-2-0, gguf]
status: raw
---

# Aleph Alpha Bienenelfe-Mini — 11.9B MoE·활성 0.65B, GGUF 8GB로 노트북에서 도는 Apache 2.0 오픈웨이트 (12-12)

12월 12~13일 독일 Aleph Alpha가 영어·독일어 오픈웨이트 모델 Bienenelfe-Mini를 공개했다. 희소 MoE 구조로 전체 파라미터 대비 토큰당 활성 파라미터가 극단적으로 작다.

## 내용

- **구조**: 전체 11.9B 파라미터, 토큰당 활성 0.65B. 네이티브 컨텍스트 262,144토큰. 추론과 도구 호출(tool calling)을 지원한다.
- **크기**: FP8 가중치 약 12.2GB, BF16 약 23.8GB (A100 1장 구동 표기). GGUF Q4_K_M 빌드 약 8GB로 노트북·CPU 실행을 겨냥한다.
- **공개 범위**: 베이스부터 강화학습 단계까지 여러 훈련 단계의 체크포인트를 Apache 2.0으로 공개 — 추가 훈련용 재료로 쓸 수 있다. 서빙은 vLLM 자체 호스팅이 권장 경로다.
- **벤치마크**: 최고 성적은 AIME 2026(영어) 86.9, 최약 항목은 Humanity's Last Exam Diamond 5.4. 전부 Aleph Alpha 자체 평가 프레임워크 수치이며 독립 검증은 없다.
- **포지셔닝**: 모델 카드는 이 모델을 연구용으로 위치 짓고, 실무 사용자에게는 상위 모델 Bienenelfe 1.1을 안내한다.

## 맥락

- 활성 0.65B라는 수치는 '다운로드 크기'와 '추론 비용'이 분리되는 희소 모델의 극단 사례다. 8GB GGUF면 Mac 노트북 로컬 추론 후보가 되고, 단계별 체크포인트 공개는 후훈련 연구 재료로서 가치가 있다.
- 위키의 로컬 실행 계보([[concepts/basalt-qwen-16gb-consumer-gpu]], [[concepts/thinking-machines-inkling-2-mini-base]])에 '활성 파라미터 최소화' 축이 추가된다.

## 주의점

- 영어·독일어 특화 모델이라 한국어 성능은 미지수다. 벤치마크는 전부 자체 평가이며, 연구용 포지셔닝을 제작사가 직접 명시했다.
