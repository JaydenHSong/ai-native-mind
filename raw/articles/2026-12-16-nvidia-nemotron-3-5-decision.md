---
title: "NVIDIA Nemotron 3.5 Decision — 내려받아 돌리는 첫 결정 모델, 8.49B·18ms·OpenMDW 1.1 (12-15)"
source_url: "https://dotsbot.co/news/nvidia-nemotron-3-5-decision-open-weight-model"
source_type: "news"
authors: ["nvidia", "dotsbot", "vectorwire", "aiagentupdate"]
published: 2026-12-15
fetched: 2026-12-16
tags: [nemotron, nvidia, decision-model, open-weights, openmdw, local-inference]
status: raw
---

# NVIDIA Nemotron 3.5 Decision — 내려받아 돌리는 첫 결정 모델, 8.49B·18ms·OpenMDW 1.1 (12-15)

12월 15일 NVIDIA가 첫 결정 모델 Nemotron 3.5 Decision을 오픈웨이트로 공개했다. 글을 생성하지 않고 상태·질문·선택지를 받아 선택지별 확률을 반환한다.

## 내용

- **사양**: 8.49B 파라미터(Mistral 기반), 128K 컨텍스트, Hugging Face에 NVFP4(권장)·BF16 체크포인트, 자체 데이터로 후훈련 가능.
- **라이선스**: OpenMDW License Agreement 1.1 — 상업·비상업 사용 허용으로 모델 카드에 표기.
- **속도**: Decision Index 중앙값 지연 약 18ms (RTX PRO 6000 1장, NVIDIA 주장) — 5~10B 구간 최저로 발표.
- **배포**: 로컬(vLLM·SGLang·llama.cpp), OpenRouter·BLACKBOX.AI 호스팅, SageMaker JumpStart·Google Cloud·Microsoft Foundry.
- **한계**: 입력은 텍스트·JSON만 (Google Gemini Decision 2의 멀티모달과 대비). 반환 신뢰도 점수는 '맞을 확률'로 보정된 값이 아니라고 NVIDIA가 경고. Artificial Analysis Decision Index 점수는 66으로 Gemini Decision 2의 79보다 낮다는 보도.

## 맥락

- [[concepts/cloudflare-clef-2-open-weight-decision-model]](12-13)에 이어 사흘 만에 두 번째 오픈웨이트 결정 모델. 판정 층을 클라우드 API가 아니라 자기 GPU에서 돌리는 선택지가 하드웨어 회사 진영에서도 나왔다.
- 로컬 에이전트 스택에서 라우팅·승인·분류 같은 반복 판정을 값싼 로컬 모델로 내리는 구성이 현실적인 기본값에 가까워졌다.

## 주의점

- 18ms와 리더보드 순위는 NVIDIA 발표·인용 보도 기준이며, 파트너 결과는 인증된 수치가 아니다.
