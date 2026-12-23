# 0029. 원인 설명 모델 · 프롬프트는 MLflow 프롬프트 레지스트리 별칭으로 바꾼다

- 상태: 승인
- 날짜: 2026-12-19
- 범위: lattae-alert, Infra

## 먼저 읽기: 아래 결정에서 바뀐 것 (2026-12-23 확인)

- 관리하는 프롬프트가 늘었다: 장 전 카드 2개, 종합 판단([0041](0041-likely-reason-first-push-and-synthesis.md)), 사건 추출과 이유 고르기([0053](0053-event-graph-for-cause.md)).
- `lattae-cause`의 champion/challenger 야간 비교는 사건 그래프를 켜면서 멈췄다([0053](0053-event-graph-for-cause.md)). 지금 상태는 [0054](0054-cause-inference-history.md)에 있다.
- MLflow는 tailnet 전용 주소로도 볼 수 있다([0031](0031-ops-consoles-tailnet-only.md)).

## 맥락

급변 원인 설명 LLM(→ 0027)을 바꾸기가 어려웠다.

- 모델 이름이 코드 기본값, Helm `llm.model`, 워커 환경 변수 `LLM_*`, Ollama pull Job에 흩어져 있었다.
- 프롬프트에 버전 이름이 없어서, 어떤 결과가 어떤 프롬프트에서 나왔는지 알 수 없었다.
- 비교는 정답 라벨 100건 벤치(`bench_cpu.py`)를 손으로 돌려 했다.
- 값을 바꾸면 전체가 한 번에 새 모델로 바뀌었다. 운영 데이터로 나란히 비교하는 길이 없었다.

설명 실행 기록(`ExplanationRun`: 생성기 · 모델 · 프롬프트 버전 · 지연 · 근거 · 자동 점검)과 사용자 평가(도움 됨/안 됨)는 이미 쌓고 있다.

## 결정

- MLflow 3.18을 batch 노드에 올린다. 메타데이터는 core postgres의 `mlflow` DB, 산출물은 PVC다. 클러스터 밖으로 열지 않고 port-forward로 본다.
- **프로필 = 모델 + 시스템 프롬프트 + 설정**(num_ctx · num_predict · 후보 수 · 발췌 수). 이 묶음을 프롬프트 레지스트리 `lattae-cause`의 한 버전(template + model_config)으로 저장한다.
- 별칭 `champion`은 운영, `challenger`는 시험이다. **모델 교체는 별칭 이동**이다. 코드 · Helm 값 수정이나 재배포가 필요 없다. 새 모델은 다음 야간 재분석이 Ollama에 받는다.
- 야간 재분석은 champion 결과를 사용자에게 반영한다. challenger가 있으면 같은 급변(하룻밤 최대 10건)을 한 번 더 돌린다. 이 결과는 `shadow`로 보내 실행 기록에만 남기고 화면은 바꾸지 않는다.
- 비교는 세 군데에서 한다.
  - lattae-alert 품질 집계: 생성기 · 모델 · 프롬프트 버전별 자동 점검
  - MLflow 실험 `lattae-cause-nightly`: 밤마다 프로필별 지표
  - MLflow 실험 `lattae-cause-bench`: 정답 라벨 벤치
- 배포 때 seed Job이 champion이 없을 때만 코드 기본값을 등록한다. 배포가 별칭으로 바꾼 모델을 되돌리지 않는다.
- MLflow가 죽거나 닿지 않으면 코드 기본값으로 돌고 challenger는 건너뛴다. 사용자 경로(급변 알림 · 원인 표시)가 MLflow에 묶이지 않는다.

## 검토한 대안

- **설정 파일 하나로 모으기(MLflow 없이)**: 교체를 쉽게 만드는 핵심(설정 한 곳, 프롬프트 버전, 도전자 실행)은 이걸로도 된다. 하지만 버전 이력, 별칭 이동, 실험 비교 화면을 직접 만들어야 하고, 바꿀 때마다 재배포가 필요하다.
- **MLflow로 모델 가중치까지 서비스**: 추론은 CPU Ollama가 맡는다(→ 0027). MLflow 모델 서빙을 더하면 메모리만 더 든다. 레지스트리에는 "어떤 Ollama 모델 + 프롬프트 + 설정"만 둔다.
- **관리형 실험 도구(W&B 등)**: 비용 0원 원칙과 데이터 외부 반출 때문에 쓰지 않는다.

## 결과

- batch 노드에 MLflow 파드 1개가 늘어난다(요청 384Mi, 상한 1Gi). DB는 기존 postgres를 쓴다.
- challenger를 켜면 야간 LLM 시간이 최대 10건분 늘어난다(CPU 건당 30초~1분 반).
- MLflow UI에는 인증이 없다. 클러스터 밖으로 열지 않고 port-forward로만 쓴다.
- 실시간 설명(`template`)은 규칙 기반이라 이 경로와 무관하다. `explainer.py`가 LLM을 부르게 되면 같은 프로필을 쓴다.
