---
title: "Thinking Machines Lab Inkling 2 Mini Base 오픈소스 — 26.4B 루프 MoE 베이스 체크포인트, 512K 컨텍스트·Apache 2.0 (12-11)"
source_url: "https://ashutoshai.com/ai-compass/2026/12/11/thinking-machines-lab-inkling-2-mini-base/"
source_type: "analysis"
authors: ["thinking-machines-lab", "ashutoshai"]
published: 2026-12-11
fetched: 2026-12-12
tags: [thinking-machines, inkling, open-weights, apache-2-0, moe, base-model]
status: raw
---

# Thinking Machines Lab Inkling 2 Mini Base 오픈소스 — 26.4B 루프 MoE 베이스 체크포인트, 512K 컨텍스트·Apache 2.0 (12-11)

12월 11일 Thinking Machines Lab이 Inkling 2 Mini Base를 Apache 2.0으로 Hugging Face(thinkingmachines/Inkling-2-Mini-Base)와 자사 Tinker 플랫폼에 공개했다.

## 내용

- **베이스 체크포인트 그대로**: Inkling 2 Mini가 후훈련되기 전의 원시 사전학습 모델이다. SFT·채팅 형식·거부 가드레일이 없어, 커스텀 페르소나·중간훈련(midtraining) 레시피·RL·정렬 연구를 'RL 이전의 깨끗한 분포'에서 시작할 수 있게 하는 것이 목적이다.
- **입력과 규모**: 텍스트+이미지 멀티모달 입력, 512K 토큰 컨텍스트.
- **루프 MoE 구조**: 24개 층 스파스 MoE 디코더, 중간 12개 층이 가중치를 공유하며 3회 루프해 토큰당 48회 유효 층 적용. 토큰마다 128개 전문가 중 8개를 라우팅해 단일 패스 활성 파라미터 3.4B, 전체 루프 기준 5.4B. 사전학습 후 전문가 2/3를 가지치기하고 큰 내부 베이스 모델에서 증류 힐링 패스를 거쳤다.
- **로컬 실행**: 체크포인트 1개가 혼합 NVFP4·MXFP8 정밀도로 약 20GB — NVIDIA DGX Spark 1대 또는 32GB 이상 VRAM GPU에서 vLLM·SGLang·Transformers로 서빙 가능, LoRA 파인튜닝 지원. Tinker에서는 raw /v1/completions 샘플링도 제공.

## 맥락

- 후훈련된 '제품 모델'이 아니라 연구용 베이스를 여는 선택은, 오픈웨이트 경쟁이 '다듬어진 챗봇 배포'에서 '훈련 파이프라인의 출발점 공유'로 확장되는 신호다.
- 약 20GB 단일 체크포인트는 Mac Studio급 통합 메모리에서도 양자화 서빙을 노려볼 수 있는 크기지만, 공식 서빙 경로는 NVIDIA GPU 기준(vLLM·SGLang)으로 MLX 경로는 아직 확인되지 않았다.

## 주의점

- 베이스 모델이라 지시 수행·안전장치를 기대하면 안 된다. 성능 수치(베이스 자체 벤치마크)는 이번 공개에서 전면에 내세우지 않았고, 대화형으로 다듬어진 Inkling 2 Mini(11월 20일 공개)와 혼동하면 안 된다.
