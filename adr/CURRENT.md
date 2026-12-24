# 지금 유효한 규칙

ADR 전체에서 **현재 지켜야 할 것만** 모았다(2026-12-23 기준). 값은 바뀔 수 있으니 코드와 Helm 값을 함께 확인한다. 이유는 링크된 ADR에 있다.

## 어디서나

- 이유, 수치, 시각을 지어내지 않는다. 문장은 검색된 자료와 계산값으로만 만든다. [0005](0005-no-fabrication.md)
- 모르는 값은 `null`이나 `—`로 둔다. 0이나 예시 데이터로 채우지 않는다. [0058](0058-admin-console-real-data-only.md)
- 저장은 자연키 유일 제약과 멱등 쓰기로 한다. 메시지는 중복해서 올 수 있다고 본다. [0007](0007-no-duplicate-data.md)
- 종목 추천, 매수 신호, 목표가를 만들지 않는다.
- 비밀값은 비공개 `environment` 레포에만 둔다. 각 레포에는 값이 빈 `.env.example`만 둔다. [0011](0011-shared-config-repo.md)

## 급변 감지와 알림 (lattae-alert)

- 사용자 푸시는 **사용자가 정한 등락률**(`move.level`, ±1~30%, 0.5%p 단위, 기본 7%)로만 보낸다. [0063](0063-user-threshold-alerts.md)
- `move.detected`(LEVEL · SPIKE)는 푸시가 아니라 원인 설명을 시작하는 신호다. [0002](0002-flink-move-detection.md) [0063](0063-user-threshold-alerts.md)
- 종목별 임계는 평일 18시에 Spark가 계산한다(수익률 95% 분위수, 3~10%). 감지기는 임계를 다 받기 전에는 판정하지 않는다. [0006](0006-nightly-profiles-spark-airflow.md) [0002](0002-flink-move-detection.md)
- FCM 토픽은 `stock-{code}-p{기준×10}`이다. data 전용 메시지이고 표시는 앱 서비스 워커가 한다. [0010](0010-fcm-topic-push.md) [0063](0063-user-threshold-alerts.md)
- 첫 알림은 LLM을 기다리지 않는다. 설명은 기본 5초까지만 기다린다. [0044](0044-nearest-and-final-inference.md)
- 평일 16:10에 하루치 체결로 감지 결과를 다시 확인한다. [0073](0073-check-live-detection-with-daily-ticks.md)
- 새 Airflow DAG는 일시정지로 등록된다. 배포 뒤 일시정지를 풀었는지 확인한다. [0073](0073-check-live-detection-with-daily-ticks.md)

## 급변 이유 (lattae-alert)

- 단계는 둘이다. **최근접 추론**(UNCONFIRMED · PARTIAL)과 **최종 추론**(CONFIRMED). 화면과 알림에 단계를 늘 밝힌다. [0044](0044-nearest-and-final-inference.md)
- 최종 추론은 그 종목을 직접 다룬 공시나 기사로만 한다. 공시는 허용한 종류만, 자료는 급변 전에 나온 것만 쓴다. [0047](0047-cause-confirmation-and-nightly-correction.md) [0061](0061-evidence-rss-inference-only.md)
- 아래 세 줄은 lattae-alert#77이 배포된 뒤부터 유효하다. [0076](0076-timing-is-not-a-reason.md)
  - 기사는 제목이 같은 방향의 주가 움직임을 말할 때만 확정한다. 급변 직전에 나왔다는 것은 이유가 아니다.
  - 사건 그래프는 확정된 급변도 판단한다. 규칙의 확정은 다른 기사가 이유를 직접 말했을 때만 푸시 없이 최근접 추론으로 바꾼다.
  - 09:00 전에 나온 기사는 오늘 움직임의 이유를 말한 것으로 세지 않는다.
- 사건 그래프가 고른 이유는 늘 최근접 추론이다. 대상은 하루 3% 이상 급변이다. [0053](0053-event-graph-for-cause.md)
- 후보는 규칙이 추리고 Qwen은 그 안에서 하나를 고르거나 고르지 않는다. 후보가 없으면 부르지 않는다. [0053](0053-event-graph-for-cause.md) [0054](0054-cause-inference-history.md)
- 기사가 이유를 직접 말하면 Qwen의 선택보다 앞세운다. [0067](0067-prefer-stated-reason-over-model-pick.md)
- Qwen이 이유가 없다고 하면 규칙이 만들어 내지 않는다. [0067](0067-prefer-stated-reason-over-model-pick.md)
- 함께 볼 소식은 규칙으로 최대 2개 붙인다. 인과로 잇는 문장은 쓰지 않는다. [0068](0068-show-other-confirmed-news-by-rule.md)
- 관련도는 규칙 값이다. 정확도나 확률로 표시하지 않는다. [0044](0044-nearest-and-final-inference.md) [0053](0053-event-graph-for-cause.md)
- 홍보 · 행사 소식은 후보에서 뺀다. 원본은 지우지 않는다. [0071](0071-filter-promotional-news.md)
- 급변 중에 나온 소식은 그 뒤로 1%p 이상 더 움직였을 때만, 점수를 낮춰 후보로 본다. [0055](0055-theme-media-sources.md)

## 사건 그래프와 웨어하우스 (lattae-alert `kg` 스키마)

- 레벨은 0 기사 카드, 1 사건, 2 이야기, 3 업종이다. 0→1→2는 승격이고 3은 분류다. [0069](0069-warehouse-levels-and-one-article-one-event.md)
- 기사 하나는 사건 하나에만 속한다. [0069](0069-warehouse-levels-and-one-article-one-event.md)
- 기사 합치기와 사건 잇기는 규칙이 한다. 카드로 합치지 않는다. [0064](0064-event-relation-rules-not-model.md) [0070](0070-article-cards-and-keep-word-merge.md)
- 관계 모델(d3.1-nano, CPU)의 결과는 `관련 소식`으로만 쓴다. `event_link`와 후보 점수에 넣지 않는다. [0066](0066-ask-related-not-follow-up.md)
- 이야기 레벨은 원인 판단에 쓰지 않는다. [0069](0069-warehouse-levels-and-one-article-one-event.md)
- 판단 결과를 사건으로 되돌려 넣지 않는다. 판단은 `kg.judgement`에 쌓는다. [0072](0072-separate-warehouse-from-cause-service.md)
- 앞 사건에는 판단 시점에 알 수 있던 자료만 쓴다. [0057](0057-data-warehouse-and-cause-review.md)

## 모델과 프롬프트

- 운영 LLM은 배치 노드 CPU의 Ollama `qwen3:4b-instruct` 하나다. 한 번에 한 건만 처리한다. 운영에 GPU는 없다. [0027](0027-llm-on-batch-cpu.md)
- 모델과 프롬프트는 MLflow 별칭(`champion` 운영, `challenger` 시험)으로 바꾼다. 코드에 박아 바꾸지 않는다. [0029](0029-mlflow-cause-profiles.md)
- `champion` 교체는 사람이 확인한(gold) 문제의 심사를 통과할 때만 한다. 규칙이나 모델이 단 라벨(silver)로 교체하지 않는다. [0075](0075-learn-from-labels-and-gate-promotion.md)
- 관계 판정층은 심사를 통과하면 자동으로 바꾸고, Qwen은 사람이 승인해야 바꾼다. [0075](0075-learn-from-labels-and-gate-promotion.md)
- 판단 뒤에 나온 기사는 채점과 라벨에만 쓴다. 모델 입력과 학습 답안에 넣지 않는다. [0075](0075-learn-from-labels-and-gate-promotion.md)
- 모델이 스스로 매긴 확신을 정확도로 쓰지 않는다. [0054](0054-cause-inference-history.md)
- 큰 모델(Qwen4 35B, llama.cpp)은 시험 뒤 내렸다. 다시 켜지 않는다. [0050](0050-retire-llamacpp-challenger.md)

## 수집과 태깅 (lattae-collector, lattae-alert)

- 외부 자료는 lattae-collector만 받아 저장한다. 알림 쪽에는 Debezium CDC로 새 행만 넘긴다. [0008](0008-collector-single-writer-cdc.md)
- 공시 본문은 나중에 채워지고 CDC로 오지 않는다. 필요하면 수집 DB에서 직접 읽는다. [0008](0008-collector-single-writer-cdc.md) [0038](0038-cause-worker-decision-and-llm.md)
- 언론사 RSS는 제목, 요약, 링크, 게시 시각만 저장한다. 게시 시각이 없으면 비워 둔다. [0061](0061-evidence-rss-inference-only.md)
- 추론용 자료로 숏폼을 만들지 않는다. [0061](0061-evidence-rss-inference-only.md)
- 업종 매체의 기사는 그 업종 종목에만 쓴다. [0055](0055-theme-media-sources.md)
- 종목 태깅은 Elasticsearch percolator로 한다. 다른 회사 이름의 일부로만 나온 종목은 뺀다. [0004](0004-percolator-tagging.md)
- 체결은 키움에서 받는다. 허용 IP가 core뿐이라 배치 노드에서 키움을 부르지 않는다. [0045](0045-tick-source-kiwoom.md)

## 종목과 태그 (StocksTag)

- 종목 마스터는 StocksTag 하나다. 이름 사전에만 있는 종목은 감시 대상이 아니다. [0028](0028-stock-master-stockstag.md)
- 태그 사전의 원본은 CSV다. 사람이 승인한 행만 반영하고 근거 검증을 끄지 않는다. [0017](0017-tag-dictionary-as-csv.md)
- 표기는 뉴스에서 쓰는 이름을 대표로 삼는다. [0018](0018-tag-canonical-naming.md)

## 앱, API, 추천

- 사용자 ID는 Firebase 토큰에서만 읽는다. [0062](0062-google-login-and-account-portfolio.md)
- 어드민은 DB에 직접 붙지 않고 lattae-api 내부 API를 서버에서 부른다. [0058](0058-admin-console-real-data-only.md)
- 피드 순위는 `tag-affinity-v2`다. v3는 등록만 하고 사용자에게 내보내지 않는다. [0037](0037-server-side-recommendation.md)
- 앱(TypeScript)과 서버(Python)의 v2 순위는 같아야 한다. 한쪽을 고치면 골든 테스트를 다시 만든다. [0037](0037-server-side-recommendation.md)
- 지표의 분모는 노출이다. YouTube는 재생과 시청을 세지 않는다. [0060](0060-behavior-and-evaluation-data.md)
- 앱을 업데이트할 때 서비스 워커 등록을 해제하지 않는다. [0035](0035-app-update-keeps-sw-registration.md)
- 합성 급변은 테스트 토픽으로만 보내고 모든 통계에서 뺀다. [0059](0059-move-test-and-stage-latency.md)

## 인프라와 배포 (Infra)

- 운영은 GCP 노드 두 대(core, batch)의 k3s다. 실시간 경로는 core, 배치와 LLM은 batch에 둔다. [0023](0023-two-nodes-core-batch.md) [0024](0024-k3s-helm.md)
- 배포는 각 레포의 main만 쓴다. 이미지는 GitHub Actions가 빌드하고 서버는 받기만 한다. [0039](0039-build-images-in-github-actions.md)
- 서버의 `/opt/lattae`와 클러스터를 손으로 고치지 않는다. [0032](0032-deploy-pipeline-pitfalls.md)
- 클라우드 자원은 Terraform으로만 만든다. 접속은 Tailscale로만 하고 22번 포트를 열지 않는다. [0025](0025-terraform-remote-state-tailscale.md)
- 운영 도구 화면은 tailnet에만 연다. [0031](0031-ops-consoles-tailnet-only.md)

## 따르지 않는 결정

| ADR | 대신 볼 것 |
| --- | --- |
| [0012](0012-tick-source.md) 체결 원천 시뮬레이터 · KIS | [0045](0045-tick-source-kiwoom.md) |
| [0014](0014-grounded-feed-visuals.md) 근거 그래픽 피드 | [0015](0015-editorial-background-feed.md) |
| [0042](0042-llamacpp-disk-streaming-background-model.md) llama.cpp 큰 모델 | [0050](0050-retire-llamacpp-challenger.md) |
| [0065](0065-decision-model-for-event-relations.md) 후속을 가리는 판정 모델 | [0066](0066-ask-related-not-follow-up.md) |
| [0038](0038-cause-worker-decision-and-llm.md) 장중 Qwen 확인, [0041](0041-likely-reason-first-push-and-synthesis.md) 장중 종합 판단 | [0053](0053-event-graph-for-cause.md). 사건 그래프를 끄면 다시 쓴다 |

아직 제안인 것: [0036](0036-availability-during-deploy.md)(배포 중 끊김 줄이기는 일부만 적용), [0049](0049-template-first-llm-async.md)(실시간 판정 모델은 쓰지 않음).

## 알려진 어긋남

- `lattae-market-state` 이력을 30일만 보관하기로 했지만 지우는 작업이 없다. [0048](0048-market-state-and-partial.md)
