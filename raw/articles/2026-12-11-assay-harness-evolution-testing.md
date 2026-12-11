---
title: "ASSAY 논문 — 하네스 수정을 '실패가 갈리는 지점'에서 반사실로 검증, 8개 설정 전부 최고·평균 +5.6점 (arXiv 2612.17171, 12-10)"
source_url: "https://arxiv.org/abs/2612.17171v1"
source_type: "paper"
authors: ["yang-meng", "jiachun-li", "qizheng-zhang", "zhenya-liu", "zhuokai-zhao", "yuxin-chen"]
published: 2026-12-10
fetched: 2026-12-11
tags: [harness-engineering, agent-evaluation, counterfactual, arxiv, llm-agents]
status: raw
---

# ASSAY 논문 — 하네스 수정을 '실패가 갈리는 지점'에서 반사실로 검증, 8개 설정 전부 최고·평균 +5.6점 (arXiv 2612.17171, 12-10)

12월 10일 arXiv에 오른 ASSAY(Meng et al., arXiv:2612.17171)는 모델을 얼린 채 프롬프트·도구·메모리·제어 로직을 고치는 '하네스 진화'의 검증법을 제안한다.

## 내용

- **문제**: 기존 방식은 실패한 궤적(outcome)만 보고 수정안을 만들고, 재실행 성공 여부로 채택을 정한다. 그러나 결과만으로는 어디서 잘못됐는지 알 수 없고, 재실행 성공이 수정 덕인지(수정이 실제로 작동한 경로였는지)도 알 수 없다.
- **방법**: (1) 궤적들을 prefix tree로 정리해 성공과 실패가 갈리는 실행 상태를 찾는다. (2) 같은 상태에서 수정 유/무 쌍으로 갈라지는 반사실(counterfactual) 실행을 돌린다. (3) 수정안 생성에 쓰지 않은 held-out 상태에서 순차 검정을 반복해, 여전히 도움이 될 때만 수정을 채택한다.
- **결과**: WebShop·ScienceWorld·AppWorld·GAIA2, Qwen3.8-27B와 DeepSeek V4.1-Flash 조합 8개 설정 전부에서 진화 기법 중 최고 점수, 동일 rollout 예산에서 가장 강한 베이스라인보다 평균 5.6점 높았다.

## 맥락

- 위키의 [[concepts/harness-engineering]] 축에 '수정을 어디서·어떻게 검증할 것인가'라는 측정 층을 더한다. 하네스 수정은 가설이고, 개입 지점에서 쌍으로 실험해야 한다는 framing은 에이전트 운영 전반에 쓸 수 있다.
