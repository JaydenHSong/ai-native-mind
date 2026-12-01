---
title: "Mistral Clipstral — 이미지·비디오·다국어 텍스트를 하나의 임베딩 공간에, 1.24B 오픈 웨이트 (11-30)"
source_url: "https://mistral.ai/news/mistral-multimodal-embed/"
source_type: "news"
authors: ["mistral-ai"]
published: 2026-11-30
fetched: 2026-12-01
tags: [mistral, clipstral, embeddings, multimodal, open-weight, retrieval, rag]
status: raw
---

# Mistral Clipstral — 이미지·비디오·다국어 텍스트를 하나의 임베딩 공간에, 1.24B 오픈 웨이트 (11-30)

> 11월 30일 Mistral AI가 Mistral Multimodal Embed(별칭 Clipstral)를 공개했다. 이미지·짧은 비디오·다국어 텍스트를 하나의 공유 임베딩 공간에 넣는 1.24B 파라미터 오픈 웨이트 듀얼 인코더다. 가중치·추론 코드·기술 보고서가 Apache 2.0으로 Hugging Face에 올라왔다.

## 내용

- **구조**: 1.24B 파라미터 — 비전 트랜스포머 409M + 비디오 시공간 인코더 50M + 텍스트 인코더 783M. 대조 학습(contrastive) 듀얼 인코더로, 이미지·비디오 클립·텍스트를 1,024차원 벡터로 변환한다. 이미지는 원래 해상도·비율 그대로, 비디오는 16프레임 균일 샘플링, 텍스트는 길이 제한 없이 처리한다.
- **성능(자사 측정)**: 4B 이하 오픈 웨이트 멀티모달 모델 중 이미지·비디오 검색 최강을 주장한다. 37개 벤치마크에서 14개 오픈 인코더와 비교했다. 이미지 검색 R@1 80.2, 비디오 검색 R@1 64.0, 이미지 분류 top-1 79.2, 비디오 분류 top-1 57.0. Qwen3-VL-Embedding-2B(2.13B) 대비 검색 1.4~2.7점 우위, 비디오 분류는 다소 뒤처진다. XM3600 36개 언어 R@1 59.7.
- **배포**: Apache 2.0 라이선스, Hugging Face에 가중치·추론 코드 공개. NVIDIA H100/H200 1장으로 구동돼 온프레미스·VPC 배포가 가능하다. Mistral Forge를 통한 도메인 특화 파인튜닝도 제공한다.
- **주의점**: 모든 수치는 Mistral 자체 측정으로 독립 검증이 없다. 학습 데이터셋은 공개하지 않았다. 모델 카드는 Public Preview 상태로, API 엔드포인트·가격·속도 제한은 아직 없다.

## 맥락

- 위키 RAG·임베딩 축. [[concepts/vector-db-embeddings]]와 교차참조할 것 — 텍스트 전용 임베딩에서 멀티모달 검색으로 확장되는 지점이다.
- confidence는 medium 이하로 다룰 것 — 벤치마크는 자사 측정, 독립 재현 없음.
