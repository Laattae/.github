# 아키텍처 결정 기록 (ADR)

라때의 구조를 바꾸는 결정을 한 건에 한 파일로 남긴다. 왜 그렇게 정했는지, 무엇을 버렸는지가 코드보다 오래 남아야 할 때 쓴다.

현재 운영 구성과 기술별 선택 이유는 [라때 아키텍처와 기술 선택 근거](../docs/tech-stack-rationale.md)에서 본다.

**지금 지켜야 할 규칙만 볼 때는 [CURRENT.md](CURRENT.md)를 먼저 읽는다.** 시험 기록은 `evidence/`에 있다.

## 목록

| 번호 | 제목 | 상태 | 범위 |
| --- | --- | --- | --- |
| [0001](0001-kafka-backbone.md) | 실시간 경로의 단계 사이를 Kafka 토픽으로 끊는다 | 승인 | lattae-alert |
| [0002](0002-flink-move-detection.md) | 급변 감지는 Flink에서 종목별 임계로 한다 | 승인 | lattae-alert |
| [0003](0003-factor-decomposition-and-escalation.md) | 시장·테마·종목 요인 분해와 재알림 규칙 | 승인 | lattae-alert |
| [0004](0004-percolator-tagging.md) | 문서 태깅은 Elasticsearch percolator로 한다 | 승인 | lattae-alert |
| [0005](0005-no-fabrication.md) | 원인을 지어내지 않는다: 원인 미확인 후 갱신 | 승인 | lattae-alert |
| [0006](0006-nightly-profiles-spark-airflow.md) | 종목 기준선은 매일 밤 Spark로 계산하고 Airflow로 돌린다 | 승인 | lattae-alert |
| [0007](0007-no-duplicate-data.md) | 중복 데이터는 어느 단계에도 남기지 않는다 | 승인 | 전체 |
| [0008](0008-collector-single-writer-cdc.md) | 수집은 콜렉터만 하고, 알림은 Debezium CDC로 받는다 | 승인 | lattae-collector, lattae-alert |
| [0009](0009-hankyung-in-collector.md) | 한국경제 RSS는 콜렉터에서 공식 원천과 함께 수집한다 | 승인 | lattae-collector |
| [0010](0010-fcm-topic-push.md) | 푸시는 종목별 FCM 토픽으로 보내고, 키 없이도 끝까지 돌린다 | 승인 | lattae-alert, lattae-app |
| [0011](0011-shared-config-repo.md) | 팀 공유 설정과 키는 비공개 environment 레포에 둔다 | 승인 | 전체 |
| [0012](0012-tick-source.md) | 실시간 체결 원천: 시뮬레이터로 시작하고 KIS를 붙인다 | 대체됨 (→ 0045) | lattae-alert |
| [0013](0013-local-stack-durability.md) | 로컬 스택은 데이터를 볼륨에 두고 디스크 상한을 건다 | 승인 | lattae-alert |
| [0014](0014-grounded-feed-visuals.md) | 피드 씬의 핵심 정보를 자료 이미지와 설명 그래픽으로 전달한다 | 폐기 (→ 0015) | lattae-feed |
| [0015](0015-editorial-background-feed.md) | 전체 배경 이미지와 기사 핵심 자막 형식으로 피드를 개선한다 | 제안 | lattae-feed |
| [0016](0016-feed-mlflow-lineage.md) | 피드 생성 시도를 MLflow 실행과 연결한다 | 제안 | lattae-feed |
| [0017](0017-tag-dictionary-as-csv.md) | 종목 태그 사전은 CSV가 원본이고, 고칠 때는 후보 → 사람 승인을 거친다 | 승인 | StocksTag |
| [0018](0018-tag-canonical-naming.md) | 태그 대표 표기는 뉴스에서 쓰는 말로 정한다 | 승인 | StocksTag |
| [0019](0019-tag-concept-per-stock.md) | 여러 축에 붙은 같은 값은 지우지 않고, 종목당 한 개념으로 센다 | 승인 | StocksTag |
| [0020](0020-tag-relations.md) | 태그 관계는 종류(is_a)와 원료(made_from)로 나눠 저장하고, 전파 규칙은 매칭 때 정한다 | 승인 | StocksTag |
| [0021](0021-tag-stoplist-and-idf.md) | 정보 없는 태그는 적재하지 않고, 흔한 태그는 남기되 매칭에서 낮춘다 | 승인 | StocksTag |
| [0022](0022-cloud-gcp-trial.md) | 운영 서버는 GCP 무료 체험 크레딧으로 띄운다 | 승인 | Infra |
| [0023](0023-two-nodes-core-batch.md) | 서버를 실시간(core)과 배치 · AI(batch) 두 대로 나눈다 | 승인 | Infra |
| [0024](0024-k3s-helm.md) | 운영 배포는 k3s와 Helm으로 한다 | 승인 | Infra, lattae-alert |
| [0025](0025-terraform-remote-state-tailscale.md) | 인프라는 Terraform으로 만들고, state는 GCS에, 접속은 Tailscale로 한다 | 승인 | Infra |
| [0026](0026-feed-content-bucket.md) | 피드 콘텐츠는 비공개 버킷에 두고 클러스터의 feed-media가 서비스한다 | 승인 | Infra, lattae-app, lattae-feed |
| [0027](0027-llm-on-batch-cpu.md) | 원인 설명 LLM은 batch 노드의 CPU에서 돌린다 | 승인 | Infra, lattae-alert |
| [0028](0028-stock-master-stockstag.md) | 종목 마스터는 StocksTag 하나로 하고, 알림 감시 종목도 여기에 둔다 | 승인 | StocksTag, lattae-api, lattae-app, lattae-alert |
| [0029](0029-mlflow-cause-profiles.md) | 원인 설명 모델 · 프롬프트는 MLflow 프롬프트 레지스트리 별칭으로 바꾼다 | 승인 | lattae-alert, Infra |
| [0030](0030-build-artifact-disk-budget.md) | 빌드 부산물은 배포마다 정리하고 core 디스크에 상한을 둔다 | 승인 | Infra |
| [0031](0031-ops-consoles-tailnet-only.md) | 관리 화면은 tailnet 전용 주소로 열고, 어드민에는 바로가기만 둔다 | 승인 | Infra, lattae-admin |
| [0032](0032-deploy-pipeline-pitfalls.md) | 서버 배포의 함정: 스크립트 적용 시점, 서버 체크아웃 직접 수정, PVC에 남는 상태 파일, 배포 중 체크아웃 변경 | 승인 | Infra |
| [0033](0033-youtube-collection-and-thumbnail-proxy.md) | YouTube 숏폼은 승인 채널에서 모으고 사람이 검수하며, 썸네일은 서버가 대신 전달한다 | 승인 | lattae-api, lattae-app, lattae-admin |
| [0034](0034-deploy-stage-timings.md) | 배포는 단계별 소요 시간을 lattae-api에 기록하고 어드민 배포 탭에서 본다 | 승인 | Infra, lattae-api, lattae-admin |
| [0035](0035-app-update-keeps-sw-registration.md) | 앱 업데이트 버튼은 서비스 워커 등록을 해제하지 않는다 | 승인 | lattae-app |
| [0036](0036-availability-during-deploy.md) | 배포 중 알림 설정 실패: 원인 후보와 대응 | 제안 | Infra, lattae-api, lattae-alert, lattae-app |
| [0037](0037-server-side-recommendation.md) | 서버 사이드 추천은 학습·서빙·평가를 한 서비스에 두고, 랭킹은 v2에서 v3로 A/B로 바꾼다 | 승인 | lattae-recommend, lattae-api, lattae-app |
| [0038](0038-cause-worker-decision-and-llm.md) | 장중 원인 확인은 뒤에서 한다: 판정 모델은 기록만, 확정은 검증을 통과한 Qwen만 | 승인 | lattae-alert, lattae-collector, Infra |
| [0039](0039-build-images-in-github-actions.md) | 운영 이미지는 GitHub Actions에서 빌드해 Artifact Registry에 올린다 | 승인 | Infra |
| [0040](0040-app-theme-status-and-feed-cache.md) | 홈 관심 테마 현황은 시장 공통 API로 받고, 피드 그리드는 메모리 캐시로 다시 그린다 | 승인 | lattae-alert, lattae-app |
| [0041](0041-likely-reason-first-push-and-synthesis.md) | 첫 알림에 사전 정리한 유력한 이유를 싣고, 장중에는 여러 신호를 종합해 다듬는다 | 승인 | lattae-alert, lattae-collector, Infra |
| [0042](0042-llamacpp-disk-streaming-background-model.md) | 백그라운드 판단은 llama.cpp로 큰 MoE 모델을 디스크에서 읽어 돌리고, 모델 선택은 MLflow 별칭으로 한다 | 대체됨 (→ 0050) | lattae-alert, Infra |
| [0043](0043-faster-helm-rollout.md) | 배포 대기를 줄인다: 워커는 바로 끝나고, Airflow는 이미지가 바뀌어도 다시 뜨지 않는다 | 승인 | Infra, lattae-alert |
| [0044](0044-nearest-and-final-inference.md) | 원인은 '최근접 추론 → 최종 추론' 두 단계로 말하고, 첫 알림에 바로 이유를 싣는다 | 승인 | lattae-alert, lattae-app |
| [0045](0045-tick-source-kiwoom.md) | 실시간 체결 원천은 키움 REST · WebSocket이고, 시뮬레이터는 급변 신호만 지어낸다 | 승인 | lattae-alert, Infra |
| [0046](0046-account-alert-inbox.md) | 앱 알림함은 계정의 보유 종목 · 알림 기준으로 서버가 걸러 보여 준다 | 승인 | lattae-api, lattae-alert, lattae-app |
| [0047](0047-cause-confirmation-and-nightly-correction.md) | 원인 확정은 그 종목을 직접 다룬 자료로만 하고, 야간 재분석이 실시간 확정을 바로잡는다 | 승인 | lattae-alert |
| [0048](0048-market-state-and-partial.md) | 업종 · 테마 동반 등락을 계속 계산하고, 직접 자료 없이 동반이면 "범위만 확인"으로 말한다 | 승인 | lattae-alert, Infra, StocksTag |
| [0049](0049-template-first-llm-async.md) | 첫 알림 문장은 템플릿으로 만들고, LLM은 비동기 일만 맡는다 | 제안 | lattae-alert |
| [0050](0050-retire-llamacpp-challenger.md) | Qwen4(llama.cpp) challenger를 내리고 llama.cpp 서버를 끈다 | 승인 | MLflow, Infra |
| [0051](0051-evidence-quality-before-more-sources.md) | 출처를 늘리기 전에 근거의 질을 고친다: 절차 공시 제외, 업종 원인 확정 시험, 실제 수급 근거 | 승인 | lattae-alert, lattae-collector, Infra |
| [0052](0052-portfolio-news-map-and-recommended-reel.md) | 내 종목을 중심으로 실제 뉴스의 연결을 보여 주고, 최고 점수 추천 릴스로 이어 준다 | 승인 | lattae-api, lattae-app |
| [0053](0053-event-graph-for-cause.md) | 급변 원인을 '종목명이 많이 나온 기사'가 아니라 사건 그래프의 마지막 조각으로 찾는다 | 승인 | lattae-alert, lattae-collector, Infra, MLflow |
| [0054](0054-cause-inference-history.md) | 급변 이유를 추론하는 구조와 프롬프트의 변화를 한곳에 기록한다 | 승인 | lattae-alert, Infra, MLflow |
| [0055](0055-theme-media-sources.md) | 업종 매체 30곳과 기업 전문지 8곳을 더해 모든 종목의 기사를 넓힌다 | 승인 | lattae-collector, lattae-alert |
| [0057](0057-data-warehouse-and-cause-review.md) | 급변 판단의 재료와 결과를 웨어하우스로 쌓고, 어드민에서 사람이 검수한다 | 승인 | lattae-alert, lattae-api, lattae-admin |
| [0058](0058-admin-console-real-data-only.md) | 운영 어드민은 로그인 뒤에만 열고 실제 데이터만 보인다. 배포도 여기서 요청한다 | 승인 | lattae-admin, lattae-api, lattae-alert, lattae-app, Infra |
| [0059](0059-move-test-and-stage-latency.md) | 급변 테스트는 합성 종목으로 운영 경로를 그대로 지나게 하고, 단계별 시각을 저장한다 | 승인 | lattae-alert, lattae-api, lattae-admin |
| [0060](0060-behavior-and-evaluation-data.md) | 추천과 급변 설명은 사용자 행동과 당시 입력을 함께 저장해 평가한다 | 승인 | lattae-api, lattae-app, lattae-alert, lattae-admin |
| [0061](0061-evidence-rss-inference-only.md) | 언론사 · 기관 RSS는 제목과 요약만 추론용으로 받고, 게시 시각이 분명한 자료만 확정에 쓴다 | 승인 | lattae-collector, lattae-alert, Infra |
| [0062](0062-google-login-and-account-portfolio.md) | 로그인은 Firebase 구글 계정으로 하고, 포트폴리오는 계정별로 서버 DB에 둔다 | 승인 | lattae-api, lattae-app |
| [0063](0063-user-threshold-alerts.md) | 급변 알림은 사용자가 종목마다 정한 등락률을 넘을 때 보낸다 | 승인 | lattae-alert, lattae-api, lattae-app |
| [0064](0064-event-relation-rules-not-model.md) | 사건 관계는 모델 대신 닮음 규칙으로 가린다 | 승인 | lattae-alert |
| [0065](0065-decision-model-for-event-relations.md) | 사건 관계 판정 모델은 후보 검색과 분리해 평가한다 | 대체됨 (→ 0066) | lattae-collector, lattae-alert, Infra |
| [0066](0066-ask-related-not-follow-up.md) | 규칙이 놓친 앞 소식만 관계 모델(d3.1-nano)에 묻고, 급변 판단에 '관련 소식'으로 보여 준다 | 승인 | lattae-alert, Infra |
| [0067](0067-prefer-stated-reason-over-model-pick.md) | 이유를 직접 말한 기사가 있으면 큐웬의 선택보다 앞세운다 | 승인 | lattae-alert |
| [0068](0068-show-other-confirmed-news-by-rule.md) | 여러 원인은 모델에 엮게 하지 않고, 확정된 다른 소식을 규칙으로 함께 보여준다 | 승인 | lattae-alert |
| [0069](0069-warehouse-levels-and-one-article-one-event.md) | 웨어하우스를 기사 · 사건 · 이야기 · 업종 네 레벨로 정리하고, 기사 하나는 사건 하나에만 넣는다 | 승인 | lattae-alert · lattae-api · lattae-admin |
| [0070](0070-article-cards-and-keep-word-merge.md) | 레벨 0에 기사별 카드를 저장하고, 기사를 합치는 규칙은 바꾸지 않는다 | 승인 | lattae-alert · lattae-admin |
| [0071](0071-filter-promotional-news.md) | 홍보 기사는 제목 규칙과 큐웬 분류로 급변 이유 후보에서 뺀다 | 승인 | lattae-alert |
| [0072](0072-separate-warehouse-from-cause-service.md) | 웨어하우스를 구축하는 일과 급변 이유를 찾는 서비스를 나눠 보고, 따로 평가한다 | 승인 | lattae-alert, Infra |
| [0073](0073-check-live-detection-with-daily-ticks.md) | 하루치 체결을 Spark로 다시 계산해 실시간 급변 감지를 점검한다 | 승인 | lattae-alert |
| [0074](0074-write-adrs-for-agents.md) | ADR은 에이전트가 읽는 문서로 관리하고, 지금 유효한 규칙은 CURRENT.md에 모은다 | 승인 | 전체 |
| [0075](0075-learn-from-labels-and-gate-promotion.md) | 모델은 라벨로 다시 배우고, 사람이 확인한 문제에서 이길 때만 바꾼다 | 승인 | lattae-alert, Infra, MLflow |
| [0076](0076-timing-is-not-a-reason.md) | 급변 직전에 나왔다는 이유만으로 원인을 확정하지 않는다 | 승인 | lattae-alert |

## 새 ADR 쓰는 법

ADR은 주로 코딩 에이전트가 읽는다. 앞부분만 읽어도 틀린 행동을 하지 않게 쓴다.

1. 다음 번호로 `NNNN-짧은-제목.md`를 만든다. 제목은 결정을 담은 문장으로 쓴다.
2. 위 목록에 한 줄 추가하고, [CURRENT.md](CURRENT.md)에 지켜야 할 규칙을 넣는다.
3. 본문은 3,000자 안으로 쓴다. 시험 표와 과정은 `evidence/NNNN-….md`로 빼고 결론만 남긴다.
4. 규칙은 "무엇을 한다 / 하지 않는다"로 쓰고, 코드에서 찾을 수 있는 이름(파일, 토픽, 환경 변수)을 적는다.
5. 세부가 바뀌면 상태 줄 바로 아래 `## 먼저 읽기: 아래 결정에서 바뀐 것`에 적는다. 문서 끝에 덧붙이지 않는다.
6. 결정을 뒤집을 때는 새 ADR을 쓰고, 옛 ADR의 상태를 `대체됨 (→ NNNN)`으로 바꾼다.

```markdown
# NNNN. 제목

- 상태: 제안 | 승인 | 대체됨 (→ NNNN) | 폐기
- 날짜: YYYY-MM-DD
- 범위: 레포 이름

## 먼저 읽기: 아래 결정에서 바뀐 것
바뀐 것이 있을 때만 둔다.

## 맥락
무엇이 문제였나. 제약은 무엇이었나.

## 결정
무엇을 하기로 했나. 하지 말아야 할 것은 무엇인가.

## 검토한 대안
무엇을 버렸고 왜 버렸나.

## 결과
좋아진 것, 감수한 것, 이후 해야 할 일.
```
