<h1 align="center">라때 (Lattae)</h1>

<p align="center">
  <b>보유 종목이 급하게 움직이면, 바로 알리고 그 이유를 근거와 함께 설명하는 포트폴리오 정보 서비스</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Flink-E6526F?style=flat-square&logo=apacheflink&logoColor=white" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" />
  <img src="https://img.shields.io/badge/Debezium-91D443?style=flat-square&logo=debezium&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" />
  <br/>
  <img src="https://img.shields.io/badge/Kubernetes%20(k3s)-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/Vue%20PWA-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
</p>

---

## 무엇을 하는가

사용자는 보유 종목과 비중만 입력합니다(계좌 연동 없음). 시스템은 이렇게 동작합니다.

- 장중 체결, 공시, 뉴스를 계속 받습니다.
- 보유 종목이 **그 종목의 평소 변동폭을 벗어나는 순간** 알림을 보냅니다.
- 알림에는 그 시점에 가장 인과성이 높은 이유(**최근접 추론**)를 함께 싣습니다.
- 이 종목을 직접 다룬 공시·기사로 확인되면 **최종 추론**으로 바꿉니다.
- 상세 화면은 왜 그렇게 추론했는지와 근거마다의 관련도를 보여 줍니다.

## 설계가 풀어야 했던 문제

| 문제 | 접근 |
|---|---|
| **같은 기준으로는 알림이 폭탄이 되거나 오지 않는다.** 바이오와 대형주의 정상 변동폭은 다르다 | 종목별 임계(1년 수익률 분위수)를 매일 밤 다시 계산한다. 지속 시간과 히스테리시스로 흔들림을 억제한다 |
| **단계마다 속도가 다르다.** 감지는 ms, 근거 검색은 s, LLM은 수십 초~수십 분이다 | 단계 사이를 Kafka 토픽으로 끊는다. 알림은 빠른 경로로 먼저 보내고, 무거운 판단은 뒤에서 한다 |
| **원인을 지어내면 안 된다** | 근거는 검색된 공시·뉴스와 계산값(업종 동반, 시장 흐름, 수급)으로만 쓴다. 최종 추론은 직접 자료와 시각 검증을 통과해야 한다 |
| **어느 문서가 어느 종목 이야기인지** 1초 안에 알아야 한다 | 문서가 들어오는 순간 ES percolator로 거꾸로 태깅한다(한국어 형태소 nori, 이름 포함 충돌은 후처리) |
| **모델을 바꾸면 전체가 한 번에 바뀐다** | 모델·프롬프트 묶음을 MLflow 레지스트리 별칭(`champion` / `challenger`)으로 관리한다. 운영 데이터로 나란히 비교한 뒤 옮긴다 |
| **예산은 클라우드 체험 크레딧뿐이다** | 관리형 서비스 대신 VM 두 대에 k3s를 올린다. LLM은 CPU에서 돌린다(큰 모델은 디스크 스트리밍) |

## 아키텍처

```mermaid
flowchart LR
  subgraph SRC[원천]
    T[키움 실시간 체결]
    C[콜렉터<br/>DART · 정책브리핑 · RSS · 일별 시세]
  end

  subgraph CORE[core 노드 · 실시간 경로]
    PG[(Postgres)]
    DBZ[Debezium CDC]
    K[(Kafka)]
    IDX[indexer<br/>ES percolator 태깅]
    FL[Flink<br/>종목별 임계 · 요인 분해]
    ES[(Elasticsearch)]
    DSP[alert-dispatcher<br/>Django · FCM 토픽 푸시]
  end

  subgraph BATCH[batch 노드 · 무거운 판단]
    EX[explainer<br/>최근접 추론]
    CW[cause-worker<br/>판정 · 종합 판단]
    LLM[Ollama · llama.cpp]
    AF[Airflow<br/>Spark 프로필 · 야간 재분석]
    ML[(MLflow<br/>champion / challenger)]
  end

  APP([앱 · PWA])

  C --> PG --> DBZ --> K
  T --> K --> FL --> K
  K --> IDX --> ES
  K --> EX --> K
  ES --> EX
  K --> DSP --> APP
  CW --> LLM
  CW --> K
  AF --> LLM
  AF -. 종목 프로필 .-> K
  ML -. 모델 · 프롬프트 .-> CW & AF
```

- **두 노드는 장애 영향의 크기로 나눴다.** core가 멈추면 서비스가 멈춘다. batch가 멈추면 추론이 늦어질 뿐, 감지와 첫 알림은 계속 나간다. LLM과 Spark가 실시간 경로의 CPU와 메모리를 빼앗지 않게 하는 것이 목적이다.
- **알림은 두 단계다.** 첫 알림은 급변 직후 explainer의 최근접 추론을 싣는다(최대 5초 대기). 직접 자료로 확인되면 최종 추론으로 갱신한다. 같은 근거면 다시 알리지 않는다.
- **멱등 키**(`종목:거래일:방향`, 칸 기록)로 at-least-once 전달에서도 한 번만 알린다.

## 핵심 결정

| 영역 | 결정 | 근거 |
|---|---|---|
| 스트리밍 | Kafka(KRaft)로 단계 분리, 원천 토픽 며칠 보존(리플레이) | [ADR 0001](https://github.com/Laattae/.github/blob/main/adr/0001-kafka-backbone.md) |
| 감지 | Flink 상태형 처리: 종목별 임계, debounce, 테마 단위 요인 분해 | [0002](https://github.com/Laattae/.github/blob/main/adr/0002-flink-move-detection.md), [0003](https://github.com/Laattae/.github/blob/main/adr/0003-factor-decomposition-and-escalation.md) |
| 검색 | ES percolator로 들어오는 순간 태깅 | [0004](https://github.com/Laattae/.github/blob/main/adr/0004-percolator-tagging.md) |
| 수집 | 콜렉터 단일 작성자 + Debezium CDC(이중 쓰기 없음) | [0008](https://github.com/Laattae/.github/blob/main/adr/0008-collector-single-writer-cdc.md) |
| 배치 | Spark 종목 프로필 + Airflow 야간 DAG | [0006](https://github.com/Laattae/.github/blob/main/adr/0006-nightly-profiles-spark-airflow.md) |
| 모델 | MLflow 별칭으로 교체·롤백, challenger는 그림자 실행 | [0029](https://github.com/Laattae/.github/blob/main/adr/0029-mlflow-cause-profiles.md), [0042](https://github.com/Laattae/.github/blob/main/adr/0042-llamacpp-disk-streaming-background-model.md) |
| 추론 | 최근접 추론 → 최종 추론, 근거는 원인으로 쓴 자료만 + 관련도 | [0041](https://github.com/Laattae/.github/blob/main/adr/0041-likely-reason-first-push-and-synthesis.md), [0044](https://github.com/Laattae/.github/blob/main/adr/0044-nearest-and-final-inference.md) |
| 인프라 | GCP 2노드 k3s, Helm 차트 하나, Terraform(GCS state), Tailscale 전용 접속 | [0023](https://github.com/Laattae/.github/blob/main/adr/0023-two-nodes-core-batch.md), [0024](https://github.com/Laattae/.github/blob/main/adr/0024-k3s-helm.md), [0025](https://github.com/Laattae/.github/blob/main/adr/0025-terraform-remote-state-tailscale.md) |
| 배포 | GitHub Actions 빌드(내용 기반 태그) → Artifact Registry → `helm upgrade --wait` | [0039](https://github.com/Laattae/.github/blob/main/adr/0039-build-images-in-github-actions.md), [0043](https://github.com/Laattae/.github/blob/main/adr/0043-faster-helm-rollout.md) |

결정 전체(대안, 결과 포함)는 [ADR 목록](https://github.com/Laattae/.github/blob/main/adr/README.md)에 있습니다.

## 레포지토리

| 레포 | 책임 |
|---|---|
| [`lattae-app`](https://github.com/Laattae/lattae-app) | Vue PWA: 홈(보유 종목·알림), 급변 상세(추론과 근거), 숏폼 피드 |
| `lattae-api` | Spring: 인증, 포트폴리오, 푸시 구독, 피드, 어드민 데이터 |
| `lattae-alert` | 실시간 경로: 감지(Flink), 태깅·추론(Python), 발송(Django), 야간 재분석 |
| `lattae-collector` | 공시·뉴스·일별 시세 수집(유일한 작성자) |
| [`lattae-recommend`](https://github.com/Laattae/lattae-recommend) | 피드 추천 학습·서빙·평가 |
| [`StocksTag`](https://github.com/Laattae/StocksTag) | 종목 마스터와 태그 사전 |
| `lattae-admin` | 운영 화면(급변, 알림, 배포 이력, 영상 검수) |
| `Infra` | Terraform, Helm 차트, 배포 파이프라인 |

## 원칙

- **지어내지 않는다.** 추론은 검색된 자료와 계산값으로만 쓴다. 단계(최근접/최종)를 늘 함께 보인다.
- **중복을 남기지 않는다.** 모든 저장 단계는 자연키 유일 제약과 멱등 쓰기를 쓴다.
- **바꿀 수 있게 기록한다.** 모델·프롬프트 변경은 MLflow로, 설계 변경은 ADR로 남긴다.
- **정보 서비스다.** 종목 추천, 매수 신호, 목표가를 내지 않는다. 원천은 공식 Open API와 공공데이터, 사용자 입력뿐이다. 뉴스는 제목·요약·원문 링크만 쓴다.
