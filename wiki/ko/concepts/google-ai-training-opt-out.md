---
title: "Google AI 학습 옵트아웃 분리 — 검색 기록 켠 채로 학습 거부 가능, 향후 활동만 적용 (11-30)"
category: concepts
tags: [google, ai-training, privacy, search-history, data-governance, opt-out]
created: 2026-12-01
updated: 2026-12-01
sources:
  - "raw/articles/2026-12-01-google-ai-training-opt-out-search-history.md"
related:
  - "[[concepts/ai-training-opt-out-robots-txt]]"
  - "[[concepts/openai-daybreak-blue-training-optout]]"
status: draft
confidence: medium
---

# Google AI 학습 옵트아웃 분리 — 검색 기록 켠 채로 학습 거부 가능, 향후 활동만 적용 (11-30)

## 쉽게 읽기

**비유**: 도서관(Google)이 "책을 계속 빌리려면 네 독서 기록을 AI 공부에 써도 된다고 동의해야 해"라고 했다가, 항의를 받고 "독서 기록은 그대로 두고, AI 공부에만 안 쓰겠다고 따로 체크할 수 있게 할게"로 바꾼 셈이다. 다만 이미 가져간 기록은 돌려주지 않는다.

| 용어 | 풀이 |
|------|------|
| **Search Services History** | Google 검색·지도·쇼핑 등에서 한 활동을 계정에 저장해 두는 기록 |
| **옵트아웃 (opt-out)** | 기본적으로 포함돼 있다가, 사용자가 직접 빠져나오는 방식 |
| **All-or-nothing** | "전부 동의하거나 전부 포기하거나" 둘 중 하나만 고를 수 있는 구조 |

## 한줄 정의

2026-11-30 — Google이 검색 기록 저장과 AI 학습 동의를 분리하는 새 설정을 발표했다. 검색 기록을 켠 채로 향후 Search 서비스 활동의 생성 AI 학습 사용을 거부할 수 있게 되며, 수개월에 걸쳐 전 세계에 순차 적용된다.

## 핵심 내용

- **변경**: 새 설정으로 Search Services History를 켠 채로 "향후 Search 서비스 활동이 생성 AI 모델 학습에 쓰이는 것"을 거부할 수 있다. Google 표현: "데이터에 대한 더 세밀한 통제".
- **기존 정책의 문제**: 6월 도입된 정책은 Google Search·Maps·Shopping·Flights·Hotels·News·Translate 활동이 AI 학습에 쓰이게 했고, 거부하는 유일한 방법이 검색 기록 저장 자체를 끄는 것이었다. 전부 아니면 전무(all-or-nothing) 구조였다.
- **반발 경과**: Electronic Frontier Foundation·Consumer Federation of America가 소비자 부담을 전가한다고 비판했고, 소비자 보호 로펌 Migliaccio & Rathod가 8월 26일 조사에 착수했다. Google은 번복 이유를 밝히지 않았다.
- **한계**: 옵트아웃은 향후 활동에만 적용된다. 이미 학습용으로 선별된 데이터는 계정과 분리돼 최대 4년까지 보관될 수 있다. 새 설정의 기본값(자동 적용인지 사용자가 직접 꺼야 하는지)은 발표에 없다. 6월 정책이 기본 적용(on by default)이었던 만큼 기본값이 실질 적용 범위를 좌우한다.

## 왜 중요한가 (1인 개발자 관점)

1. **학습 데이터 동의의 기준이 움직인다**: "기록 저장 = 학습 동의"라는 묶음이 깨졌다. 제품의 데이터 동의 UX를 설계할 때 '저장'과 '학습'을 분리하는 것이 새 기준이 된다.
2. **기본값이 실질이다**: 설정이 있어도 기본값이 학습 허용이면 대부분 사용자는 그대로 학습 대상이 된다. 새 설정의 기본값이 공개될 때까지 실효성은 미지수다.
3. **소급 적용은 안 된다**: 이미 수집된 데이터는 최대 4년 보관 가능. '지우면 끝'이 아니라 '선별된 뒤에는 분리 보관'이라는 구조를 알아야 한다.
4. **압박이 통했다**: 시민단체 비판 + 로펌 조사 착수 약 3개월 만에 정책이 번복됐다. 데이터 정책 변경에 외부 감시·법적 압박이 실제로 작용한 사례다.

## 모순 플래그 (긴장)

- **'더 세밀한 통제' vs '기본값 미공개'**: Google은 통제 강화를 내세웠지만, 새 설정이 기본 켜짐인지 꺼짐인지 밝히지 않았다. 기본값이 학습 허용이면 '통제 강화'는 체감되지 않는다.
- **향후 활동만 vs 이미 수집된 데이터**: 옵트아웃이 미래에만 적용되고 과거 데이터는 최대 4년 보관된다는 점은 발표에 명시되지 않았고, TechCrunch·How-To Geek의 후속 확인으로 알려졌다.

## 한계 (명시)

- Google 기업 블로그 원문이 아니라 TechCrunch·Gizmodo·How-To Geek 등 2차 보도 교차 확인으로 정리했다. confidence medium.
- 적용 범위가 Flights·Hotels·News·Translate까지 새 설정에 포함되는지는 발표가 세 가지(Search·Maps·Shopping)만 예시로 들어 미확인이다.

## 관련 개념

- [[concepts/ai-training-opt-out-robots-txt]] — 4대 랩의 AI 학습 거부 단일 robots.txt 토큰 합의, 같은 '학습 거부' 축의 다른 방식
- [[concepts/openai-daybreak-blue-training-optout]] — OpenAI Daybreak Blue 세션의 학습 대상 전환과 별도 옵트아웃 약속, 같은 시기의 대조 사례

## 참고 소스

- [Google AI 학습 옵트아웃 분리 — 검색 기록 켠 채로 학습 거부 가능, 향후 활동만 적용 (11-30)](raw/articles/2026-12-01-google-ai-training-opt-out-search-history.md)
