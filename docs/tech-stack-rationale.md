# 라때 아키텍처와 기술 선택 근거

2026-12-23 KST 기준. `Infra`의 [기술 선택 근거 원본](https://github.com/Laattae/Infra/blob/d528702/docs/tech-stack-rationale.md)을 현재 코드·배포 구조에 맞춰 다시 썼다. 운영 워크로드와 공개 플래그, 연결된 저장소의 기본 브랜치를 확인했다. 성능 수치는 측정한 경로와 표본에 한해 해석한다.

라때는 보유 종목의 급변을 알리고, 그 시점에 확인할 수 있는 뉴스·공시·시장 자료로 이유를 설명한다. 체결 감지와 발송은 모델 호출과 분리한다. 사용자는 앱에서 원인과 근거를 확인하고, 운영자는 실제 감지·발송 기록과 판단 후보를 다시 검토한다. 뉴스 연결 지도와 숏폼 추천은 보유 종목의 정보를 탐색하는 별도 기능이다.

## 현재 운영 구성

```mermaid
flowchart LR
    ticks[키움 체결] --> kafka[(Kafka)]
    news[뉴스·DART·정책·일별 시세] --> collector[lattae-collector]
    collector --> cpg[(수집 PostgreSQL)]
    cpg --> cdc[Debezium·Kafka Connect]
    cdc --> kafka
    kafka -->|수집 DB 변경 토픽| bridge[CDC 브리지]
    bridge -->|정규화한 문서와 시세| kafka
    kafka --> indexer[Indexer · 역태깅]
    indexer --> es[(Elasticsearch)]
    kafka --> flink[Flink · 급변 감지]
    flink --> kafka
    kafka --> first[Explainer · 첫 근거]
    es --> first
    cpg --> graph[Event graph worker · 후보와 선행 경로]
    es --> graph
    graph --> ollama[Ollama · Qwen]
    graph --> pg[(서비스 PostgreSQL · 사건 그래프)]
    graph --> es
    graph --> kafka
    first --> kafka
    kafka --> dispatcher[Django · 알림 저장 및 FCM 발송]
    dispatcher --> pg
    dispatcher --> fcm[FCM]
    fcm --> app[Vue PWA]
    airflow[Airflow · Spark 기준선 및 장 마감 작업] --> kafka
    mlflow[MLflow · 프롬프트와 실험] -.-> graph
    pg --> api[Spring Boot API]
    es --> api
    api --> app
    api --> admin[Next.js Admin]
    api --> recommend[FastAPI 추천]
    media[피드 미디어·공개 YouTube 카탈로그] --> recommend
```

### 1. 수집을 분리하고 같은 데이터를 여러 경로에서 쓴다

| 기술 | 현재 역할 | 선택 이유와 트레이드오프 |
| --- | --- | --- |
| **Python 수집기 + PostgreSQL** | `lattae-collector`가 DART, 정책·기관·기업 자료, 언론 RSS, 일별 시세를 수집 DB에 저장한다. 발행 시각, 최초 수집 시각, 원문·요약 범위와 출처를 보존한다. DART는 목록을 받은 뒤 중요 공시 본문을 별도로 확보한다. | 원천을 서비스마다 다시 호출하면 결과 시점과 중복 처리 기준이 달라진다. 단일 작성자와 PostgreSQL의 키·제약으로 수집량과 출처를 일관되게 관리하고, 외부 요청 한도를 수집기에서 통제한다. [ADR 0007](../adr/0007-no-duplicate-data.md) · [0008](../adr/0008-collector-single-writer-cdc.md) · [0051](../adr/0051-evidence-quality-before-more-sources.md) |
| **Debezium + Kafka Connect + CDC 브리지** | 수집 DB 변경을 Kafka로 전달한다. 브리지가 기사·공시와 일별 시세를 `raw.documents`와 `ref.daily-price` 계약에 맞춘다. 사건 그래프는 수집 DB도 읽어 기사·공시와 나중에 채워진 본문을 받는다. | DB 저장과 Kafka 발행을 수집기에서 각각 수행하면 일부 성공을 복구하기 어렵다. 기록된 변경을 전파하면 색인 소비 경로를 재생할 수 있다. 원문 뒤늦은 보강은 그래프가 별도로 읽어서 기존 태깅 이벤트의 중복 발행을 줄인다. [ADR 0008](../adr/0008-collector-single-writer-cdc.md) |
| **Kafka KRaft** | 체결, 문서, 급변 감지, 임계 통과, 설명, 종목 프로필의 생산·소비 사이에서 완충한다. Flink와 시장 상태 워커는 같은 체결을 별도로 소비한다. | 모델이나 색인 처리 지연이 체결 수집을 막지 않도록 한다. 보존 기간 안에서 원천과 소비 위치를 재생할 수 있고 Debezium과 Flink 연결을 함께 운영할 수 있다. 단일 브로커는 비용을 줄이는 대신 가용성 한계가 있다. 중복은 저장 키와 멱등 처리로 다룬다. [ADR 0001](../adr/0001-kafka-backbone.md) · [0007](../adr/0007-no-duplicate-data.md) |
| **Elasticsearch + nori·percolator** | 새 문서에 저장된 종목·업종 쿼리를 대어 미리 태깅한다. 문서·급변·시장 상태를 색인해 근거 조회와 뉴스 연결 지도에 재사용한다. | 급변마다 전체 기사에 종목명 검색을 수행하는 비용을 앞 단계의 역태깅으로 옮긴다. 한국어 토큰화와 이름 포함 충돌 후처리도 적용한다. ES는 조회용이며 수집 DB가 문서의 원본이다. 사건·판단 이력의 기준은 서비스 PostgreSQL에 있다. [ADR 0004](../adr/0004-percolator-tagging.md) · [0052](../adr/0052-portfolio-news-map-and-recommended-reel.md) |

업종 매체 30곳과 기업 전문지 8곳을 추가한 뒤, 첫 운영 수집에서는 추가 출처 37곳에서 1,098건이 들어왔다. 업종 매체의 기사에도 종목 관계, 동반 움직임, 발행·수집 시점 검사를 적용한다. 전문지 여부만으로 근거가 강해지지 않는다. [ADR 0055](../adr/0055-theme-media-sources.md)

### 2. 급변 감지와 원인 설명은 처리 속도가 다르다

| 기술 | 현재 역할 | 선택 이유와 트레이드오프 |
| --- | --- | --- |
| **키움 REST·WebSocket + Flink** | 키움의 실제 체결을 받아 종목별 평소 변동폭, 지속 시간, 히스테리시스와 프로필을 사용해 `move.detected`와 `move.level`을 생성한다. 시장·테마·종목 요인도 계산한다. | 고정 임계 하나를 모든 종목에 적용하면 변동성에 따라 과발송이나 누락이 생긴다. Flink의 키별 상태, 타이머, 체크포인트, 프로필 갱신을 쓰면 이런 정책을 복구 가능한 상태로 관리한다. 주요 선택 이유는 처리량보다 상태 정합성이다. [ADR 0002](../adr/0002-flink-move-detection.md) · [0003](../adr/0003-factor-decomposition-and-escalation.md) · [0045](../adr/0045-tick-source-kiwoom.md) |
| **시장 상태 워커** | 체결과 기준 데이터를 집계해 시장·업종·테마 상황을 ES에 둔다. 키움 투자자별 실측 순매수로 테마 카드를 채우며, 장중 개인의 미집계 값은 구분한다. | 사용자 API나 모델이 브로커를 다시 호출하지 않아도 같은 시점의 집계를 공유한다. 범위·수치가 확인된 자료만 원인 문맥에 사용한다. [ADR 0048](../adr/0048-market-state-and-partial.md) · [0051](../adr/0051-evidence-quality-before-more-sources.md) |
| **Python explainer + Django + FCM** | 첫 근거는 빠른 규칙 경로에서 만들고, Django가 알림과 설명 실행·발송 기록을 저장한다. 임계별 FCM 토픽을 사용하고, 계정 알림함은 보유 종목과 설정으로 필터링한다. | 첫 알림을 모델의 추론 시간에 묶지 않는다. 사용자별 동일 푸시를 반복 요청하는 대신 토픽으로 전달하고, 저장 키와 임계 기록으로 중복 발송을 제어한다. 발송 성공 기록에서 단말 수신 시각까지 알 수는 없다. [ADR 0010](../adr/0010-fcm-topic-push.md) · [0046](../adr/0046-account-alert-inbox.md) · [0059](../adr/0059-move-test-and-stage-latency.md) |
| **PostgreSQL 사건 그래프 + Qwen** | `event-graph-worker`가 문서를 사건으로 묶고 규칙으로 선행 경로를 잇는다. 확인할 사건을 Qwen으로 추출하고 점수 상위 후보에서 급변을 설명할 사건 하나를 고른 뒤 원문과 대조한다. | 키워드가 많이 나온 기사와 사건 진행 단계는 다르다. 시간·관계·방향은 코드가 제한하고, Qwen은 근거를 읽어 후보를 비교한다. 기존 PostgreSQL에서 사건·문서·간선을 함께 추적할 수 있어 별도 그래프 DB를 운영할 부담이 작다. [ADR 0053](../adr/0053-event-graph-for-cause.md) · [0054](../adr/0054-cause-inference-history.md) |

12월 23일 운영의 그래프 워커는 공개 경로가 켜져 있고 하루 등락률 3% 이상 급변을 대상으로 한다. 사건 그래프가 내보내는 설명은 `PARTIAL`에 해당하는 최근접 추론이다. 이미 확인된 설명을 덮지 않으며, 고른 사건이 주가를 설명할 근거가 없으면 기존 미확인 상태를 유지한다. 급변이 진행되는 중에 나온 기사는 그 기사 이후 추가 움직임을 설명하는 범위에서만 후보가 된다. [ADR 0047](../adr/0047-cause-confirmation-and-nightly-correction.md) · [0053](../adr/0053-event-graph-for-cause.md) · [0055](../adr/0055-theme-media-sources.md)

### 3. 배치·추론 자원과 운영 기록을 따로 다룬다

| 기술 | 현재 역할 | 선택 이유와 트레이드오프 |
| --- | --- | --- |
| **Spark** | 일별 가격으로 종목별 변동 기준선과 시장·테마 요인용 프로필을 만든다. 검증한 프로필을 Kafka와 ES에 반영한다. | 장기간의 시세를 쓰는 계산을 실시간 체결과 분리한다. 현재 규모에서는 단일 프로세스 배치도 가능하다. 분리된 입력·출력과 재실행 가능한 데이터 작업이 더 중요했다. [ADR 0006](../adr/0006-nightly-profiles-spark-airflow.md) |
| **Airflow** | 장 마감 후 작업의 의존성·검증·재시도·이력과 백업을 관리한다. 운영의 그래프 모드에서는 야간 설명 작업이 빈 이유를 룰로 채우는 경로를 사용한다. | 프로필 산출과 검증·배포 순서를 개별 cron으로 맞추는 비용이 커진다. 배치 작업은 작업별로 실행되고 실시간 감지와 분리된다. 12월 23일에 Airflow 배포가 Ready임을 확인했다. Ready 상태와 개별 DAG 실행 성공은 다른 지표다. [ADR 0006](../adr/0006-nightly-profiles-spark-airflow.md) · [0053](../adr/0053-event-graph-for-cause.md) |
| **Ollama + Qwen** | 배치 노드 CPU에서 사건 추출, 후보 선택, 장 전 카드 등 모델 호출을 제공한다. | 비용과 메모리 제약에서 같은 런타임을 공유하되, 모델이 오래 걸려도 발송 경로는 이어져야 한다. llama.cpp로 큰 MoE 모델을 디스크에서 읽은 시험은 표본에서 유효한 개선을 확인하지 못했고 지연이 컸다. 해당 서버와 비교 별칭은 운영에서 내렸다. [ADR 0027](../adr/0027-llm-on-batch-cpu.md) · [0050](../adr/0050-retire-llamacpp-challenger.md) |
| **MLflow** | 원인 설명 프로필의 버전·별칭과 실험 지표를 관리한다. 기존 모델과 비교 후보를 구분하고 어떤 프롬프트를 썼는지 확인할 수 있다. | 배포 파일만 보면 실험 결과나 전환 효과를 재현하기 어렵다. 추론 런타임과 실험 기록을 분리하고, 레지스트리 조회가 실패할 때 코드 기본값을 사용한다. [ADR 0029](../adr/0029-mlflow-cause-profiles.md) · [0054](../adr/0054-cause-inference-history.md) |
| **서비스 PostgreSQL + 운영 어드민** | 알림 단계 지연, FCM 결과, 사건과 근거, 선택·대안 경로·탈락 사유, 모델·프롬프트, 검수, 수집·저장 용량과 급변 뒤 시세를 담는다. | 한 급변의 판단과 운영 관측을 연결하려고 기존 데이터베이스의 테이블과 조회 API를 활용한다. 실제 데이터가 없으면 결측을 표시한다. 사후 수익률은 회고 지표로 남긴다. [ADR 0057](../adr/0057-data-warehouse-and-cause-review.md) · [0059](../adr/0059-move-test-and-stage-latency.md) |

## 급변 원인 판정 모델 도입 구조

**상태는 제안이며 로컬 실험을 마쳤다.** 운영에서 Qwen이 하는 일은 사건 추출과 최종 원인 후보 선택이다. 도입을 검토하는 판정 모델은 두 사건의 관계만 분류한다. 행사 재보도와 같은 사업의 실제 승인·집행을 구분하는 일이 목표다. Alert 기본 브랜치에는 상투어를 줄이고 제목·본문 닮음을 확인하는 규칙과 오프라인 실험 도구가 추가됐다. [ADR 0064](../adr/0064-event-relation-rules-not-model.md) · [ADR 0065](../adr/0065-decision-model-for-event-relations.md)

```mermaid
flowchart LR
    docs[기존 기사와 원공시·정정공시] --> provenance[원문·참조·판단 시점 확인]
    provenance --> search[선행 사건 후보 검색]
    search --> direct[명시적 원공시와 계약 참조 룰]
    search --> model[모호한 쌍만 판정 모델]
    direct --> shadow[섀도 기록과 검수]
    model --> shadow
    shadow -. 승인 후 제한 적용 .-> edge[검증된 선행 사건 간선]
    edge -. 시간·범위 검증 .-> live[기존 급변 원인 선택]
```

- **후보 검색**에서 원공시 접수번호와 같은 발행 주체를 먼저 확인하고, 필요한 정정공시와 늦게 확보한 원문을 보강한다. 후보에 들지 못한 문서는 관계 모델이 판정할 수 없으므로 검색 재현율과 간선 판정 성능을 각각 측정한다.
- **판정**은 `follow_up`, `same_event`, `separate`, `insufficient` 중 하나다. 검증된 새 단계가 있는 `follow_up`만 방향 간선 후보가 된다. 실제로 알려진 시각과 문서 리비전을 확인하고, 같은 날짜라도 선후 관계가 확인되지 않으면 보류한다. 같은 사건의 재보도는 근거 후보로 활용할 수 있다.
- **운영 격리**는 기본값이 꺼진 섀도 모드, 제한된 큐·시간·호출량, 버전이 있는 관측 기록으로 한다. 모델 실패 시 기존 경로를 계속 사용한다. 실제 간선 적용 전에는 기존 대비 오연결, 회복한 후속, 원인 선택 변화, 처리량을 나란히 검토한다.
- **모델 선택**은 로컬에서 확인한 품질과 비용을 함께 본다. 47쌍에서 룰은 후속 1/7·오연결 4건, laya-ko 4지선다는 2/7·오연결 1건이었다. Laya 지연 P95는 3.32초였고 후보 검색을 포함하면 적중한 후속은 1건이었다. d3.1-nano는 CPU에서 한 쌍당 약 71~139초가 걸려 4쌍으로 중단했다. 후속 556쌍 실험에서 laya-ko 판정 헤드 재학습은 정밀도 15%, 검색 특징 결합은 20%, 시간순 평가에서는 8%였다. 별도의 AI 라벨 표본이며 사람 검수와 Linux 운영 성능은 확인이 필요하다. 검색·원문 보강 뒤 검수 데이터를 확보해 재평가한다. [ADR 0064](../adr/0064-event-relation-rules-not-model.md) [laya-ko 학습 코드](https://github.com/2nugu/laya-ko-decision-onnx/blob/ac5933b504a18bedf697deff6c61282dbf204b8c/scripts/train.py) · [d3.1-nano 모델 카드](https://huggingface.co/vllm-sr/d3.1-nano)

## 앱·어드민·추천을 연결하는 기술

| 기술 | 현재 역할과 선택 이유 |
| --- | --- |
| **Spring Boot + Firebase 인증 + PostgreSQL** | `lattae-api`가 계정의 포트폴리오·알림함·피드 상호작용을 API로 제공한다. 로그인 토큰에서 계정을 확인해 앱의 요청 데이터와 계정 권한을 분리하고, 상태와 평가 기록은 DB에서 재사용한다. 어드민에는 검증된 내부 읽기·검수 경로를 중계한다. [ADR 0046](../adr/0046-account-alert-inbox.md) · [0060](../adr/0060-behavior-and-evaluation-data.md) |
| **Vue PWA + IndexedDB + AntV G6** | Vue 앱은 설치 가능한 웹 앱과 FCM을 제공한다. 짧은 조회 캐시와 진행 중 요청 공유를 사용한다. 계정별 IndexedDB outbox는 피드·평가 이벤트의 재전송을 지원한다. G6 연결 지도는 구독 종목을 크게 두고 실제 기사 동시 언급을 보여 준다. 시각적 중요도는 주가 영향 확률과 구분한다. [ADR 0040](../adr/0040-app-theme-status-and-feed-cache.md) · [0052](../adr/0052-portfolio-news-map-and-recommended-reel.md) · [0060](../adr/0060-behavior-and-evaluation-data.md) |
| **FastAPI 추천 서비스** | `lattae-recommend`가 서버 카탈로그와 선호·시청 이력으로 순위를 계산한다. API 뒤에 두어 인증과 데이터 계약을 한곳에서 관리한다. 서버 오류에는 앱의 v2 순위로 이어진다. v3 학습 스위치는 켜져 있지만 현재 앱의 API 경로는 A/B 옵션을 전달하지 않아 서버가 v2를 기본으로 할당한다. [ADR 0037](../adr/0037-server-side-recommendation.md) |
| **Next.js Admin** | 실제 데이터 웨어하우스와 경로 비교·검수, 등락 알림 단계별 지연, 배포 기록과 숏폼 운영을 본다. 앱과 다른 운영 사용 사례를 분리해 권한·검색·검수 흐름을 관리한다. [ADR 0031](../adr/0031-ops-consoles-tailnet-only.md) · [0034](../adr/0034-deploy-stage-timings.md) · [0057](../adr/0057-data-warehouse-and-cause-review.md) · [0060](../adr/0060-behavior-and-evaluation-data.md) |
| **GCS + feed-media + YouTube 임베드** | 자체 영상은 비공개 버킷과 미디어 제공 서비스를 통해 전달한다. YouTube는 공개 검수된 카탈로그에서 임베드하며, 공개 영상 썸네일은 API가 대신 가져온다. 앱은 출처를 표시한다. 자체 영상은 실제 재생을 집계하고 YouTube 영상은 노출·클릭·반응을 기록한다. 영상 생성기의 실험·렌더링과 공개 미디어 경로를 분리했다. [ADR 0026](../adr/0026-feed-content-bucket.md) · [0033](../adr/0033-youtube-collection-and-thumbnail-proxy.md) · [피드 생성 ADR](https://github.com/Laattae/lattae-feed/tree/main/docs/adr) |

## 인프라와 배포

| 기술 | 현재 역할 | 선택 이유와 트레이드오프 |
| --- | --- | --- |
| **GCP VM 두 대 + k3s + Helm** | core는 Kubernetes 컨트롤 플레인과 Kafka·Flink·DB·검색·주요 웹 서비스를 맡고, batch는 Airflow와 Ollama, 사건 그래프 워커를 맡는다. Helm에서 리소스 요청·상한, 스케줄링, 준비 검사와 활성 플래그를 관리한다. | CPU 모델과 Spark 부하를 실시간 감지·발송에서 격리한다. GKE 같은 관리형 서비스에 비해 비용을 통제하기 쉽지만, core와 단일 상태 서비스는 별도 고가용성 구성이 필요하다. [ADR 0022](../adr/0022-cloud-gcp-trial.md) · [0023](../adr/0023-two-nodes-core-batch.md) · [0024](../adr/0024-k3s-helm.md) |
| **Terraform + GCS state + Tailscale** | VPC, 방화벽, VM, 저장·백업, 인프라 상태를 코드로 관리한다. 원격 state는 GCS에 두고 운영 노드와 관리 도구 접속은 tailnet으로 제한한다. | 환경을 재현하고 적용 전에 변경을 검토한다. 원격 상태의 일관성을 관리하며, 공인 SSH 개방 없이 팀 운영 접근을 제공한다. [ADR 0025](../adr/0025-terraform-remote-state-tailscale.md) · [0031](../adr/0031-ops-consoles-tailnet-only.md) · [인프라 다이어그램](https://github.com/Laattae/Infra/blob/main/docs/diagrams/terraform-gcp.drawio) |
| **Traefik + cert-manager** | 공개 앱과 API의 도메인·HTTPS 진입을 라우팅하고 인증서를 갱신한다. 내부 서비스는 클러스터 Service로 연결한다. | k3s의 ingress를 사용해 VM 규모에서 라우팅과 인증서를 선언적으로 관리한다. [ADR 0024](../adr/0024-k3s-helm.md) |
| **GitHub Actions + Artifact Registry + Helm** | 외부 러너에서 바뀐 이미지를 빌드하고 레지스트리에 저장한다. 배포는 tailnet을 통해 Helm으로 적용하고 소요 시간을 어드민에 기록한다. | 운영 노드와 빌드의 CPU·디스크 경합을 줄인다. 소스 기반 이미지 태그와 Helm 리비전으로 무엇이 배포됐는지 추적하고 복구할 수 있다. [ADR 0034](../adr/0034-deploy-stage-timings.md) · [0039](../adr/0039-build-images-in-github-actions.md) · [0043](../adr/0043-faster-helm-rollout.md) |

[전체 아키텍처 결정 기록](../adr/README.md)
