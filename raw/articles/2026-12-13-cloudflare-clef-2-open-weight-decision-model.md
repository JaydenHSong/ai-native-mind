---
title: "Cloudflare Clef 2 출시 — Apache 2.0 오픈웨이트 결정 모델, 이미지 32장·약 0.1초 판정 (12-12)"
source_url: "https://www.marktechpost.com/2026/12/12/cloudflare-clef-2-decision-model-workers-ai/"
source_type: "news"
authors: ["cloudflare", "marktechpost"]
published: 2026-12-12
fetched: 2026-12-13
tags: [cloudflare, clef-2, decision-model, open-weights, apache-2-0, workers-ai]
status: raw
---

# Cloudflare Clef 2 출시 — Apache 2.0 오픈웨이트 결정 모델, 이미지 32장·약 0.1초 판정 (12-12)

12월 12~13일 Cloudflare가 2세대 결정(decision) 모델 Clef 2를 공개하고 Workers AI에 올렸다 (식별자 `@cf/cloudflare/clef-2`).

## 내용

- **결정 전용 모델**: 글을 생성하지 않고 예/아니오·택일 같은 유형화된 질문에 선택지별 확률을 돌려준다. Qwen MoE 백본 기반, 전체 57B 파라미터 (Hugging Face 표기).
- **스펙 상향**: 컨텍스트 65,536토큰, 요청당 이미지 최대 32장 (1세대 4장 → 8배). 중앙값 지연 PhishNChips 기준 201ms → 109ms (약 0.1초).
- **가격**: Workers AI 기준 입력 100만 토큰당 $0.24, 출력 토큰 무료. Transformers·vLLM·Docker Model Runner로 자체 호스팅 가능.
- **라이선스**: 가중치 Apache 2.0으로 Hugging Face 공개 — 회사 규모와 무관하게 상업 사용 가능.
- **벤치마크**: Cloudflare 자체 비교표 12개 중 9개 1위라고 발표. PhishNChips 정확도 99.8 (Baseten Bison 1의 98.1 대비). 다만 ToolRet에서는 65.3 nDCG@10으로 Bison 1(72.9)에 뒤지고, ToolRet·가전·가격 항목에서 경쟁 모델에 밀린다.
- **미공개**: 활성 파라미터 수와 자체 호스팅 VRAM 요구량은 공개되지 않았고, 독립 검증은 아직 인용되지 않았다.

## 맥락

- 어제 다룬 Grafana Gavel([[concepts/grafana-o11y-gavel-open-weight-agent-judge]])에 이어 '생성하지 않고 판정만 하는 모델'이 오픈웨이트로 잇따라 나오는 흐름. 라우팅·분류·에이전트 판정을 내 장비에서 돌릴 수 있게 된다.
- 위키의 [[concepts/semantic-decision-engine]] 계보(Clairic → Gavel → Clef 2)가 두꺼워진다. 출력 토큰 무료 + 입력 $0.24/M는 판정 호출을 대량으로 거는 에이전트 구조에서 비용 곡선을 바꾼다.

## 주의점

- 벤치마크 수치는 Cloudflare 자체 챈지로그 기준이며 독립 검증이 없다. 활성 파라미터·VRAM 미공개라 로컬 구동 가능 범위는 아직 단정할 수 없다.
