# 0024. 운영 배포는 k3s와 Helm으로 한다

- 상태: 승인
- 날짜: 2026-12-18
- 범위: Infra, lattae-alert

## 먼저 읽기: 아래 결정에서 바뀐 것 (2026-12-23 확인)

- 이미지는 core가 아니라 GitHub Actions에서 빌드해 Artifact Registry에 올린다([0039](0039-build-images-in-github-actions.md)). Argo CD는 도입하지 않았고, Actions가 서버의 배포 스크립트를 실행한다.

## 맥락

로컬에서는 docker compose로 스택 전체를 돌려 왔다. 서버가 두 대가 되면서(→ 0023) compose로는 서버 간 주소, Kafka listener, 포트 개방, 배포 스크립트를 서버마다 손으로 맞춰야 한다. 실제 운영 방식에 가까운 경험(선언형 배포, 자동 재시작, 롤백)도 얻고 싶었다. 운영 기간은 2주라 옮기는 데 1~2주를 쓸 수는 없었다.

## 결정

두 서버에 k3s(경량 쿠버네티스)를 설치하고, 스택 전체를 Helm 차트 하나(`Infra/deploy/k8s/lattae`)로 배포한다.

- core가 k3s 서버(컨트롤 플레인 겸 워커), batch가 에이전트다. cloud-init이 설치한다.
- **서비스 이름을 compose와 같게 둔다**(`kafka`, `postgres`, `elasticsearch`, `ollama` …). 앱의 접속 설정을 바꾸지 않아도 된다.
- 상태가 있는 서비스(Kafka · ES · Postgres 2개)는 오퍼레이터 없이 단일 인스턴스 StatefulSet으로 직접 쓴다. 자원을 아끼고 설정을 직접 설명할 수 있게 하려는 것이다.
- 입구는 k3s 기본 Traefik, 인증서는 cert-manager(Let's Encrypt HTTP-01)가 맡는다. Caddy는 웹앱 정적 파일만 서비스한다.
- 토픽 생성 · 커넥터 등록 · 모델 받기는 리비전마다 이름이 바뀌는 Job으로 한다. 컨슈머는 initContainer로 토픽 · DB가 준비될 때까지 기다린다.
- Airflow 작업은 DockerOperator 대신 KubernetesPodOperator로 띄운다. DAG는 `LATTAE_TASK_RUNNER`(docker | k8s)로 둘 다 지원해 로컬 compose는 그대로 쓴다.
- 이미지는 core에서 빌드해 클러스터 안 사설 레지스트리에 올리고, 태그는 레포 커밋 해시를 쓴다. 비밀값은 environment 레포(→ 0011)에서 Secret으로 만든다.

## 검토한 대안

- **VM 2대 + compose**: 1~2일이면 되지만 서버 간 설정을 손으로 맞춰야 하고 롤백 · 자동 복구가 없다.
- **GKE**: 관리형이지만 노드 시스템 파드 오버헤드가 크고, 체험 계정의 vCPU 8개 안에서 서비스에 쓸 자원이 줄어든다. LoadBalancer도 월 $18 이상이다.
- **전부 오퍼레이터(Strimzi · ECK · CloudNativePG · Flink/Spark Operator)**: 실무에 가깝지만 노드당 1~2GB를 더 쓰고 옮기는 데 1~2주가 걸린다.
- **Helm 없이 매니페스트**: 리소스가 50개 가까이 되고 도메인 · 이미지 태그 · 자원 값을 여러 곳에서 고쳐야 한다. 배포 이력과 롤백(`helm rollback`)도 잃는다.
- **Jenkins**: 서버를 하나 더 운영해야 한다. CI는 GitHub Actions로 한다.

## 결과

- 첫 배포에서 리소스 49개가 떴고 파드 17개가 정상 동작했다. 수집 → CDC → 색인 → 검색까지 끝까지 흐르는 것을 확인했다.
- `helm --wait`는 처음에 두 곳에서 멈췄다. 첫 소비자를 기다리는 PVC, 그리고 TTL로 먼저 지워진 Job 때문이다. Airflow가 공유 PVC를 붙이게 하고 Job TTL을 없애 고쳤다.
- 사설 레지스트리는 인증이 없고 core와 수명을 같이한다. CI/CD를 붙일 때 Artifact Registry(GitHub OIDC로 키 없이 push)와 Argo CD로 바꾼다.
