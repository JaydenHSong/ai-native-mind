---
title: "Vector Database & Embeddings"
category: concepts
tags: [vector-db, embeddings, rag, pinecone, pgvector, chroma]
created: 2026-04-09
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-mistral-clipstral-multimodal-embed.md"
  - "raw/notes/2026-04-09-vector-db-embeddings.md"
related:
  - "[[concepts/rag]]"
  - "[[concepts/ai-memory-systems]]"
status: active
confidence: high
---

# Vector Database & Embeddings

## 쉽게 읽기

**비유**: 글을 **숫자 좌표**로 바꿔 놓고(임베딩), 비슷한 뜻끼리는 좌표가 가깝게 앉게 한다. 질문도 같은 방식으로 좌표로 바꾼 뒤, **가까운 이웃**을 찾는 창고가 벡터 DB다. “강아지”와 “개”가 가까이 있는 식이다.

| 용어 | 풀이 |
|------|------|
| **Embedding** | 문장을 고차원 **숫자 벡터**로 바꾼 것 |
| **Vector DB** | 벡터를 많이 저장하고 **빠르게 이웃 검색**하는 DB |
| **ANN** | 정확히 1등만 찾기보다 **아주 빠르게 거의 맞는 후보**를 찾는 알고리즘 계열 |

## 한줄 정의

텍스트를 고차원 벡터로 변환(Embedding)하고, 시맨틱 유사도로 검색하는 DB(Vector DB). [[concepts/rag|RAG]]의 기반 인프라.

## 핵심 내용

### Embedding이란?

텍스트를 **고차원 숫자 벡터**로 변환 (보통 768~3072차원).
- 의미가 비슷한 텍스트 = 벡터 공간에서 가깝게 위치
- "강아지"와 "개"는 수학적으로 비슷

### Vector DB 역할

1. **저장**: 대량의 임베딩 벡터
2. **검색**: 쿼리 벡터와 유사한 벡터 찾기 (ANN 알고리즘)
3. **필터링**: 메타데이터 조건 결합

### 2026 시장

- 글로벌 시장: **$3.2B** (2025), 연 24% 성장
- 모든 주요 DB가 프로덕션 수준

## 주요 Vector DB 비교

| DB | 강점 | 약점 | 적합 |
|----|------|------|------|
| **Pinecone** | 수십억 벡터 확장, 관리형 | 비용, 종속 | 엔터프라이즈 |
| **pgvector** | Postgres 통합, 트랜잭션 | 500만 벡터 이상 저하 | **2026 기본 추천** |
| **Chroma** | 배포 간단, 로컬 친화적 | 매우 큰 규모 부적합 | 프로토타입, 1인 |
| **Weaviate** | 하이브리드 검색, 필터링 | 복잡 | 복잡한 검색 |
| **Qdrant** | Rust 기반, 빠름 | 상대적 신생 | 성능 우선 |
| **Milvus** | 대규모 분산 | 복잡 | 10억+ 벡터 |

### Chroma 성능
100K 벡터 기준 **p50 20ms, p90 90ms**. 4-8GB RAM으로 수백만 벡터 처리.

## 1인 개발자 선택 가이드

```
프로토타입     → Chroma (로컬, 무료)
MVP/초기 프로덕션 → pgvector (Postgres 스택 활용)
확장 단계      → Pinecone or Qdrant Cloud
```

## 임베딩 모델 옵션

| 제공자 | 모델 | 특징 |
|--------|------|------|
| **OpenAI** | text-embedding-3-small | $0.02/1M, 기본값 |
| **OpenAI** | text-embedding-3-large | 고품질 |
| **Cohere** | embed-v3 | 다국어 강함 |
| **Voyage AI** | voyage-3 | 코드/문서 특화 |
| **로컬** | BGE, sentence-transformers | 무료, 프라이버시 |

## 2026-12-01 보강 — Mistral Clipstral: 텍스트 전용에서 멀티모달 검색으로

11월 30일 Mistral AI가 Mistral Multimodal Embed(별칭 Clipstral)를 공개했다. 이미지·짧은 비디오·다국어 텍스트를 하나의 공유 임베딩 공간에 넣는 1.24B 파라미터 오픈 웨이트 듀얼 인코더다.

- **구조**: 비전 트랜스포머 409M + 비디오 시공간 인코더 50M + 텍스트 인코더 783M. 대조 학습 듀얼 인코더로, 모든 입력을 1,024차원 벡터로 변환한다. 이미지는 원래 해상도·비율 그대로, 비디오는 16프레임 균일 샘플링, 텍스트는 길이 제한 없이 처리한다.
- **성능(자사 측정)**: 4B 이하 오픈 웨이트 멀티모달 모델 중 이미지·비디오 검색 최강을 주장한다. 37개 벤치마크에서 14개 오픈 인코더와 비교했다. 이미지 검색 R@1 80.2, 비디오 검색 R@1 64.0, 이미지 분류 top-1 79.2, 비디오 분류 top-1 57.0. Qwen3-VL-Embedding-2B(2.13B) 대비 검색 1.4~2.7점 우위, 비디오 분류는 다소 뒤처진다. XM3600 36개 언어 R@1 59.7.
- **배포**: Apache 2.0 라이선스, Hugging Face에 가중치·추론 코드 공개. NVIDIA H100/H200 1장으로 구동돼 온프레미스·VPC 배포가 가능하다. Mistral Forge를 통한 도메인 특화 파인튜닝도 제공한다.
- **이 페이지와의 연결**: 임베딩이 텍스트 전용에서 이미지·비디오까지 넓어지면, RAG의 "검색" 계층도 멀티모달이 된다. 사진·영상 자료를 텍스트 질의로 찾는 검색 시스템을 만들 때, 텍스트 임베딩 모델 옆에 두는 선택지가 생겼다.
- **한계**: 모든 수치는 Mistral 자체 측정으로 독립 검증이 없다. 학습 데이터셋은 공개하지 않았다. 모델 카드는 Public Preview 상태로, API 엔드포인트·가격·속도 제한은 아직 없다.

## RAG 파이프라인

```
[Documents]
    ↓ Chunking (300-1000자)
[Chunks]
    ↓ Embedding
[Vectors] → Vector DB

[User Query]
    ↓ Embedding
[Query Vector]
    ↓ Similarity search
[Top-K Chunks]
    ↓ Context injection
[LLM] → Answer
```

## 성능 고려사항

- 100만 미만 벡터: 대부분 DB가 한 자리 ms 응답
- **차이는 임베딩 API 지연시간보다 작음**
- DB 선택보다 **임베딩 모델 선택**이 더 중요할 수 있음

## [[concepts/rag|RAG]]와의 관계

Vector DB는 RAG의 "검색" 계층. 임베딩은 RAG의 "표현" 계층.

## [[concepts/ai-memory-systems|AI Memory Systems]]과의 관계

장기 메모리의 Semantic memory 저장소로도 활용.

## 참고 소스

- [Vector DB 리서치](raw/notes/2026-04-09-vector-db-embeddings.md)
- [Vector DB Comparison 2026 (Encore)](https://encore.dev/articles/best-vector-databases)
- [pgvector vs Pinecone (Encore)](https://encore.dev/articles/pgvector-vs-pinecone)
- [Mistral Clipstral — 이미지·비디오·다국어 텍스트를 하나의 임베딩 공간에, 1.24B 오픈 웨이트 (11-30)](raw/articles/2026-12-01-mistral-clipstral-multimodal-embed.md)
