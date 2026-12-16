---
title: "Gemini Decision 2 — 글을 쓰지 않는 프론티어 결정 모델, 입력 $0.10/1M·출력 $0 (12-15)"
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/"
source_type: "news"
authors: ["google", "artificial-analysis", "agentscamp"]
published: 2026-12-15
fetched: 2026-12-16
tags: [gemini-decision-2, decision-model, google, multimodal, pricing, agent-judge]
status: raw
---

# Gemini Decision 2 — 글을 쓰지 않는 프론티어 결정 모델, 입력 $0.10/1M·출력 $0 (12-15)

12월 15일 Google이 Gemini Decision 2를 출시했다. 생성 모델이 아니라 **결정 모델** — 텍스트·이미지·오디오·영상·PDF 입력과 고정 질문을 받아 각 선택지의 확률을 한 번에 반환하고, 출력 토큰은 0이다.

## 내용

- **가격**: 입력 $0.10/1M 토큰, 출력 $0 — Decision 1과 동일. 공유 입력은 질문 수와 무관하게 요청당 한 번만 과금, AI Studio 무료 티어 제공.
- **규모**: 한 요청에 최대 1,000개 질문(예/아니오·객관식 2~255지·루브릭 점수), 컨텍스트 262,144 토큰.
- **성능**: Artificial Analysis Decision Index 79점(1위 타이, 전작 대비 +13), 지연 중앙값 약 120~170ms (제3자 측정 123ms).
- **용도**: 계약·PDF 컴플라이언스 검사 수십 개를 한 번에, 에이전트 대화 기록에 대한 루브릭 검사를 256K 컨텍스트로.

## 맥락

- 12월 13일 다룬 [[concepts/cloudflare-clef-2-open-weight-decision-model]]와 같은 날 NVIDIA도 오픈웨이트 결정 모델을 냈다 — '판정 전용 모델'이 하루에 세 개가 된 셈이다. 차이는 멀티모달·긴 컨텍스트(Google) vs 로컬 다운로드(NVIDIA) vs 셀프호스팅(Cloudflare).
- 에이전트 시스템에서 '심판·라우팅·가드레일' 층이 범용 LLM 호출에서 전용 저가 모델로 분리되는 흐름이 가격표로 굳어졌다.

## 주의점

- 속도·정확도 수치는 Google 발표와 Artificial Analysis 지수 기준. 무료 티어는 데이터가 제품 개선에 쓰일 수 있어 민간감 파일은 제외해야 한다.
