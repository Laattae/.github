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
- 알림에는 그 시점에 확인한 근거로 고른 **최근접 추론**을 함께 표시합니다. 근거가 부족하면 원인 미확인 상태로 둡니다.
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
| **컴퓨팅 예산이 제한적이다** | VM 두 대에 k3s를 올려 실시간과 배치 부하를 분리한다. 원인 설명은 배치 노드의 Ollama CPU에서 실행한다 |

## 아키텍처

- Kafka와 Flink가 체결에서 급변을 잡고, Django가 알림을 저장해 FCM으로 발송한다. 빠른 근거 생성 경로는 모델 호출과 분리한다.
- 수집 DB의 기사·공시를 기사 → 사건 → 이야기 → 업종 네 레벨의 웨어하우스로 정리하고, 사건 사이를 이어 사건 그래프를 만든다. [ADR 0069](https://github.com/Laattae/.github/blob/main/adr/0069-warehouse-levels-and-one-article-one-event.md)
- 급변이 나면 규칙이 그래프에서 후보를 추리고 Ollama의 Qwen이 하나를 고르거나 고르지 않는다. 어드민에서 선택한 경로와 대안, 제외 사유를 검수할 수 있다.
- 규칙이 잇지 못한 앞 소식은 관계 모델(d3.1-nano)이 CPU로 확인해 급변 판단에 관련 소식으로 보여 준다. [ADR 0066](https://github.com/Laattae/.github/blob/main/adr/0066-ask-related-not-follow-up.md)

전체 구성도와 기술별 선택 이유는 [라때 아키텍처와 기술 선택 근거](https://github.com/Laattae/.github/blob/main/docs/tech-stack-rationale.md)에 있습니다.

## 핵심 결정

| 영역 | 결정 | 근거 |
|---|---|---|
| 스트리밍 | Kafka(KRaft)로 단계 분리, 원천 토픽 며칠 보존(리플레이) | [ADR 0001](https://github.com/Laattae/.github/blob/main/adr/0001-kafka-backbone.md) |
| 감지 | Flink 상태형 처리: 종목별 임계, debounce, 테마 단위 요인 분해 | [0002](https://github.com/Laattae/.github/blob/main/adr/0002-flink-move-detection.md), [0003](https://github.com/Laattae/.github/blob/main/adr/0003-factor-decomposition-and-escalation.md) |
| 검색 | ES percolator로 들어오는 순간 태깅 | [0004](https://github.com/Laattae/.github/blob/main/adr/0004-percolator-tagging.md) |
| 수집 | 콜렉터 단일 작성자 + Debezium CDC(이중 쓰기 없음) | [0008](https://github.com/Laattae/.github/blob/main/adr/0008-collector-single-writer-cdc.md) |
| 배치 | Spark로 종목별 급변 기준을 계산하고, 하루치 체결로 실시간 감지를 다시 점검한다. Airflow가 돌린다 | [0006](https://github.com/Laattae/.github/blob/main/adr/0006-nightly-profiles-spark-airflow.md), [0073](https://github.com/Laattae/.github/blob/main/adr/0073-check-live-detection-with-daily-ticks.md) |
| 모델 | Ollama에서 Qwen 실행, MLflow에서 프롬프트·실험 버전 관리 | [0029](https://github.com/Laattae/.github/blob/main/adr/0029-mlflow-cause-profiles.md), [0050](https://github.com/Laattae/.github/blob/main/adr/0050-retire-llamacpp-challenger.md) |
| 추론 | 사건 그래프의 후보와 선행 경로를 비교하고, 원인과 검수 이력 저장 | [0053](https://github.com/Laattae/.github/blob/main/adr/0053-event-graph-for-cause.md), [0057](https://github.com/Laattae/.github/blob/main/adr/0057-data-warehouse-and-cause-review.md) |
| 인프라 | GCP 2노드 k3s, Helm 차트 하나, Terraform(GCS state), Tailscale 전용 접속 | [0023](https://github.com/Laattae/.github/blob/main/adr/0023-two-nodes-core-batch.md), [0024](https://github.com/Laattae/.github/blob/main/adr/0024-k3s-helm.md), [0025](https://github.com/Laattae/.github/blob/main/adr/0025-terraform-remote-state-tailscale.md) |
| 배포 | GitHub Actions 빌드(내용 기반 태그) → Artifact Registry → `helm upgrade --wait` | [0039](https://github.com/Laattae/.github/blob/main/adr/0039-build-images-in-github-actions.md), [0043](https://github.com/Laattae/.github/blob/main/adr/0043-faster-helm-rollout.md) |

결정 전체(대안, 결과 포함)는 [ADR 목록](https://github.com/Laattae/.github/blob/main/adr/README.md)에 있습니다.

## 레포지토리

| 레포 | 책임 |
|---|---|
| [`lattae-app`](https://github.com/Laattae/lattae-app) | Vue PWA: 홈(보유 종목·알림), 급변 상세(추론과 근거), 숏폼 피드 |
| `lattae-api` | Spring: 인증, 포트폴리오, 푸시 구독, 피드, 어드민 데이터 |
| `lattae-alert` | 실시간 경로: 감지(Flink), 태깅·추론(Python), 발송(Django), 종목별 기준 계산(Spark) |
| `lattae-collector` | 공시·뉴스·일별 시세 수집(유일한 작성자) |
| [`lattae-recommend`](https://github.com/Laattae/lattae-recommend) | 피드 추천 학습·서빙·평가 |
| `lattae-feed` | 경제 기사로 뉴스 숏폼 영상을 만든다(대본, 음성, 이미지, 자막) |
| [`StocksTag`](https://github.com/Laattae/StocksTag) | 종목 마스터와 태그 사전 |
| [`NewsTag`](https://github.com/Laattae/NewsTag) | 경제 뉴스 테마 분류 실험. 피드 태그는 이 레포의 키워드 사전을 쓴다 |
| `lattae-admin` | 운영 화면(급변 원인 검수, 데이터 웨어하우스, 배포 이력, 영상 관리) |
| `Infra` | Terraform, Helm 차트, 배포 파이프라인 |

## 원칙

- **지어내지 않는다.** 추론은 검색된 자료와 계산값으로만 쓴다. 단계(최근접/최종)를 늘 함께 보인다.
- **중복을 남기지 않는다.** 모든 저장 단계는 자연키 유일 제약과 멱등 쓰기를 쓴다.
- **바꿀 수 있게 기록한다.** 모델·프롬프트 변경은 MLflow로, 설계 변경은 ADR로 남긴다.
- **정보 서비스다.** 종목 추천, 매수 신호, 목표가를 내지 않는다. 공식 데이터와 뉴스·공시, 사용자 입력을 활용하고 근거의 출처와 원문 링크를 제공한다.
