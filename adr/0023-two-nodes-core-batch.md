# 0023. 서버를 실시간(core)과 배치 · AI(batch) 두 대로 나눈다

- 상태: 승인
- 날짜: 2026-12-18
- 범위: Infra

## 먼저 읽기: 아래 결정에서 바뀐 것 (2026-12-23 확인)

- core에 업종 · 테마 계산(`market-state`), 추천(`lattae-recommend`), 키움 체결 수신이 더해졌다.
- batch에 MLflow, 장 전 카드(`premarket`), 원인 확인(`cause-worker`), 사건 그래프(`event-graph-worker`)가 더해졌다. batch가 죽으면 첫 알림은 대기 문구나 미리 만든 카드로 나가고, 이유는 워커가 돌아온 뒤 이어서 간다([0044](0044-nearest-and-final-inference.md)).
- batch 디스크는 큰 모델 시험 때문에 40GB에서 80GB로 늘렸다(Infra#33). 디스크 크기를 바꿔도 Terraform이 서버를 다시 만들지 않게 했다. 그 모델은 [0050](0050-retire-llamacpp-challenger.md)에서 내렸다.

## 맥락

GCP 체험 한도(vCPU 8개) 안에서 8코어/32GB 한 대와 4코어/16GB 두 대 중 하나를 골라야 했다. 비용은 거의 같다. 실제 운영을 가정한 구조로 만들고 싶었다.

이중화 없이 서버를 나누면 두 대가 모두 살아 있어야 서비스가 돌아가므로 오히려 장애 확률이 늘어난다. 나누는 의미가 있으려면 한쪽이 죽어도 핵심 기능이 살아 있는 경계로 나눠야 한다.

## 결정

장애가 났을 때 영향의 크기로 나눈다.

| 노드 | 사양 | 올리는 것 | 죽으면 |
| --- | --- | --- | --- |
| core | e2-standard-4, 고정 공인 IP | 입구(Traefik) · 웹앱 · API · 알림(Django) · Kafka · Flink · ES · Postgres 2개 · Debezium · 콜렉터 · 색인 | 서비스 전체가 멈춘다(한 대일 때와 같다) |
| batch | e2-standard-4, 들어오는 포트 없음 | Airflow · Spark 작업 · Ollama(LLM) · explainer · 운영 화면 | 야간 배치가 늦어지고 원인은 "원인 미확인" 문구로 대체된다(→ 0005). 급변 감지와 푸시는 계속 나간다 |

- 두 서버는 같은 영역(zone)에 두어 내부 통신을 무료로 한다.
- 노드 라벨(`lattae.io/role=core|batch`)로 워크로드 배치를 정한다(→ 0024).
- batch는 Cloud NAT(월 $30 이상) 대신 임시 공인 IP로 나가기만 하고, 방화벽은 Tailscale UDP만 연다.

## 검토한 대안

- **8코어/32GB 한 대**: 구성이 가장 단순하고 메모리를 유연하게 나눠 쓴다. 하지만 Spark · LLM이 CPU · 디스크 I/O · 페이지 캐시를 몰아 쓰면 실시간 경로가 같이 느려진다. compose의 `cpus`/`mem_limit`은 CPU · 메모리만 나눈다.
- **웹 · API와 DB를 나누기**: 둘 다 살아 있어야 서비스가 돌아가서 장애 확률만 늘어난다.
- **2코어/12GB 두 대(OCI)**: [0022](0022-cloud-gcp-trial.md)에서 OCI를 접으며 함께 버렸다.

## 결과

- 배치 · LLM 부하가 실시간 알림 지연에 영향을 주지 않는다.
- 서버 간 통신(Kafka · Postgres · ES)이 생겼다. 쿠버네티스 Service 이름으로 묶어 앱 설정은 바꾸지 않았다.
- 한 노드의 남는 메모리를 다른 노드가 쓸 수 없다. 현재 메모리 요청량은 core 약 7GB, batch 약 5GB다.
