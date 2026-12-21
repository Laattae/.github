# 0050. Qwen4(llama.cpp) challenger를 내리고 llama.cpp 서버를 끈다

- 상태: 채택(MLflow 별칭 정리 완료, Infra PR 리뷰 중)
- 날짜: 2026-12-22
- 범위: MLflow 프롬프트 레지스트리, Infra(차트)
- 관련: [0042](0042-llamacpp-disk-streaming-background-model.md)를 대체한다(서버 구성과 `llamacpp/` 라우팅 코드는 남긴다)

## 맥락

- [0042](0042-llamacpp-disk-streaming-background-model.md)에서 batch 노드에 llama.cpp 서버를 두었다. Qwen4-35B-A3B(UD-Q2_K_XL)를 `lattae-cause@challenger`로 등록해 야간 재분석에서 champion(qwen3:4b-instruct)과 비교했다.
- 2026-12-21 야간 재분석을 수동으로 한 번 돌렸다. 대상은 급변 158건이다. 이미 야간 확정된 42건은 건너뛰었다.

| | champion qwen3:4b | challenger Qwen4-35B-A3B |
|---|---|---|
| 처리 | 116건(실패 0) | 3건(실패 0) |
| 확정(CONFIRMED) | 0 | 0 |
| 건당 시간 중앙값 | 42초 | 32분(20분 · 33분 · 49분) |

- challenger가 본 3건(유한양행, 기아, SK하이닉스)은 champion도 모두 미확정이었다. 이 표본에서 정확도가 나아졌다는 근거는 없다.
- 속도는 champion의 약 45배 느리다. 2 vCPU에서 mmap으로 디스크를 읽기 때문이다. 하루 150건 안팎을 밤사이(약 12시간)에 처리하려면 건당 5분 안쪽이어야 하는데, 그보다 6배 이상 느리다.
- 서버는 batch 노드의 CPU 1~2개, 메모리 3Gi, 디스크 26GB를 늘 잡고 있다.

## 결정

1. **MLflow**: `lattae-cause@challenger` 별칭을 지운다. 버전 2는 기록으로 남기고 `retired` 태그에 이유를 적는다. champion은 버전 1(qwen3:4b-instruct) 그대로다.
   - 다른 프롬프트(lattae-synthesis, lattae-premarket-group, lattae-premarket-stock)는 champion만 있고 모두 qwen3다. 영향이 없다.
   - 야간 재분석은 challenger가 없으면 champion만 돌린다(`cause_profiles`가 None을 돌려준다). 코드 변경은 없다.
2. **Infra**: `llamacpp.enabled: false`. Deployment, Service, PVC를 내린다.
   - 템플릿과 lattae-alert의 `llamacpp/` 라우팅은 남긴다. 다시 시험할 때는 값 하나와 별칭 하나만 바꾸면 된다.

## 검토한 대안

- **challenger를 하룻밤 1~2건 품질 표본으로만 남긴다**: 표본 3건이 모두 champion과 같은 결과였다. 몇 주를 모아도 의미 있는 비교가 되기 어렵고, 그동안 서버 자원을 계속 쓴다.
- **더 작은 양자화 또는 더 작은 모델**: Q2보다 더 줄이면 정확도 손실이 커진다. 4B~8B급 dense 모델은 Ollama champion과 같은 경로로 시험하는 편이 간단하다.
- **batch 노드 증설(CPU · 메모리)**: 2026-12까지 비용을 낮게 유지한다는 목표와 맞지 않는다.

## 결과

- batch 노드의 CPU, 메모리 3Gi, 디스크 26GB를 돌려받는다.
- 원인 판단의 정확도 문제는 그대로 남는다. 이번 야간에 champion이 후보가 약한 116건에서 하나도 확정하지 못했다.
- 다음에 볼 것: 프롬프트와 후보 수집(근거 0건이 대부분이었다) 쪽 개선을 champion 경로에서 MLflow challenger로 시험한다.
