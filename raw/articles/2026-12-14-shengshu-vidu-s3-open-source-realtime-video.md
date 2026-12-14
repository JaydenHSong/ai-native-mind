---
title: "Shengshu Vidu S3 오픈소스 — 소비자 GPU에서 1080p 실시간 아바타·라이브 영상 편집 (12-13)"
source_url: "https://ialocale.it/en/news?category=model-release"
source_type: "news"
authors: ["shengshu-ai", "ialocale"]
published: 2026-12-13
fetched: 2026-12-14
tags: [shengshu, vidu-s3, video-generation, open-source, realtime, avatar]
status: raw
---

# Shengshu Vidu S3 오픈소스 — 소비자 GPU에서 1080p 실시간 아바타·라이브 영상 편집 (12-13)

12월 13일 Shengshu AI가 Vidu S3 코드를 오픈소스 저장소로 공개했다. 실시간 상호작용 영상 생성이 소비자 GPU 환경으로 내려오는 사례다.

## 내용

- **Avatar (Pro/Mini)**: 인물 사진(포트레이트)을 립싱크와 몸동작으로 애니메이션화하는 실시간 말하는 아바타.
- **Editing**: 라이브 카메라 피드나 녹화 영상을 텍스트 프롬프트로 실시간 변환한다.
- **해상도·하드웨어**: 소비자 GPU 여러 장(multiple consumer GPUs) 구성에서 1080p 스트리밍을 표기한다. 모델은 Hugging Face에 공개됐다.

## 맥락

- 어제 다룬 [[concepts/google-magenta-realtime-3-laptop]]가 '실시간 오디오'의 로컬화였다면, Vidu S3는 '실시간 영상'의 같은 방향 움직임이다. 영상 생성의 로컬 실행 계보(Wan 계열)에서 배치 생성이 아닌 실시간 스트리밍이 소비자 하드웨어 표기까지 왔다.
- 라이브 편집은 방송·스트리밍·화상 맥락에서 지연이 곧 제품 조건이 되는 영역이라, 클라우드 API와 로컬 실행의 경계가 갈리는 지점이다.

## 주의점

- 보도 범위가 짧아 모델 크기, 라이선스 종류, GPU 장수·VRAM 같은 구동 조건의 세부 수치는 확인되지 않았다. '오픈소스'의 정확한 범위(코드만인지 가중치 포함인지, 라이선스 조항)도 원본 저장소에서 재확인이 필요하다.
