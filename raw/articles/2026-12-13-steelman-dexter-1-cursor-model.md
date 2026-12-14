---
title: "Steelman Labs Dexter-1 — 0.8B 오픈 모델이 기획 모델 대신 마우스를 움직인다 (12-13)"
source_url: "https://ravilution.ai/gazette/topics/local-open-models"
source_type: "news"
authors: ["steelman-labs", "ai-gazette"]
published: 2026-12-13
fetched: 2026-12-13
tags: [steelman-labs, dexter-1, computer-use, open-model, planner-executor]
status: raw
---

# Steelman Labs Dexter-1 — 0.8B 오픈 모델이 기획 모델 대신 마우스를 움직인다 (12-13)

12월 13일 AI Gazette 보도. Steelman Labs의 Dexter-1은 화면을 영상으로 보며 커서를 움직이는 0.8B(8억) 파라미터 오픈 모델이다.

## 내용

- **역할 분담**: 큰 모델이 작업을 기획(planning)하고, Dexter-1은 '버튼을 눌러라' 같은 짧은 지시를 받아 실제 마우스 조작을 실행한다.
- **성능 주장**: OpenAI 기획 모델과 짝을 이루면 어려운 벤치마크에서 선두 코딩 에이전트와 대등한 성적을 더 낮은 비용에 냈다고 보도 (구체 수치는 원 보도에 없음).
- **하드웨어**: 게이밍 그래픽카드 1장으로 구동 — 컴퓨터 사용(computer use)의 실행층을 로컬·저가로 분리할 수 있다는 제안.

## 맥락

- 컴퓨터 사용 에이전트의 비용 대부분은 '화면을 보고 클릭하는' 반복 실행에서 나온다. 실행층을 0.8B 로컬 모델로 떼어 내면 프론티어 모델 호출은 기획과 어려운 판단에만 쓸 수 있다 — [[concepts/ai-orchestration]]의 planner-executor 분업이 모델 크기 차원에서도 벌어지는 사례.
- 어제 Astra의 persistent mode처럼 '오래 일하는 에이전트'가 늘수록, 값싼 실행층의 가치는 커진다.

## 주의점

- 벤치마크 이름·수치가 보도에 명시되지 않은 초기 보도 단계. 비용 절감 폭은 독립 확인이 필요하다.
