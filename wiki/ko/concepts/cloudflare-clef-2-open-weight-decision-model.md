---
title: "Clef 2 — 글을 쓰지 않고 판정만 하는 오픈웨이트 결정 모델"
category: concepts
tags: [cloudflare, clef-2, decision-model, open-weights, apache-2-0]
created: 2026-12-13
updated: 2026-12-13
sources:
  - "raw/articles/2026-12-13-cloudflare-clef-2-open-weight-decision-model.md"
related:
  - "[[concepts/semantic-decision-engine]]"
  - "[[concepts/grafana-o11y-gavel-open-weight-agent-judge]]"
  - "[[concepts/cloudflare-clairic-system-one-extraction]]"
status: draft
confidence: medium
---

# Clef 2 — 글을 쓰지 않고 판정만 하는 오픈웨이트 결정 모델

## 쉽게 읽기

AI가 긴 글을 쓰는 대신 '예/아니오'나 '이것/저것' 같은 답에 각각 몇 퍼센트쯤 맞을지 숫자만 돌려주는 모델이다. 판단이 0.1초 만에 끝나고, 내려받아 내 장비에서 돌릴 수 있는 허가(Apache 2.0)라 남의 서버에 데이터를 보내지 않아도 된다.

## 한줄 정의

Clef 2 — 글을 쓰지 않고 판정만 하는 오픈웨이트 결정 모델

## 핵심 내용

- 전체 57B 파라미터, Qwen MoE 백본. 컨텍스트 65,536토큰, 요청당 이미지 최대 32장 (1세대 4장 → 8배).
- 중앙값 지연: PhishNChips 기준 201ms → 109ms. Workers AI 가격 입력 $0.24/M, 출력 무료. 식별자 `@cf/cloudflare/clef-2`.
- 자체 비교표 12개 중 9개 1위 주장. PhishNChips 99.8 vs Bison 1 98.1. 단 ToolRet 65.3으로 Bison 1(72.9)에 뒤지고 가전·가격 항목에서도 밀린다.
- 가중치는 Hugging Face에 Apache 2.0으로 공개, Transformers·vLLM·Docker Model Runner 자체 호스팅 가능. 활성 파라미터·VRAM 요구량은 미공개, 독립 검증 없음.

## 왜 중요한가

결정 모델이 잇따라 오픈웨이트로 나오는 흐름(Grafana Gavel에 이어)이 확인됐다. 라우팅·분류·에이전트 판정처럼 '생성 없이 판단만' 필요한 자리는 이제 내 장비에서 Apache 2.0으로 돌릴 수 있고, 출력 무료 가격 구조는 판정 호출을 대량으로 거는 에이전트 설계의 비용 곡선을 바꾼다. 단, 활성 파라미터·VRAM 미공개라 로컬 구동 범위는 아직 검증 대상이다.

## 관련 개념

- [[concepts/semantic-decision-engine]]
- [[concepts/grafana-o11y-gavel-open-weight-agent-judge]]
- [[concepts/cloudflare-clairic-system-one-extraction]]

## 참고 소스

- [Clef 2 — 글을 쓰지 않고 판정만 하는 오픈웨이트 결정 모델](raw/articles/2026-12-13-cloudflare-clef-2-open-weight-decision-model.md)
