# 0031. 관리 화면은 tailnet 전용 주소로 열고, 어드민에는 바로가기만 둔다

- 상태: 승인
- 날짜: 2026-12-20
- 범위: Infra, lattae-admin

## 맥락

MLflow, Airflow, Flink, Kibana, Kafka UI 같은 관리 화면은 처음부터 인터넷에 열지 않았다. Tailscale에 붙은 기기에서 `kubectl port-forward`로만 봤다(→ 0025). 그런데 볼 때마다 kubeconfig를 받고 터미널에서 port-forward를 켜야 해서, 운영 중에 바로 들어가기 어려웠다.

어드민 대시보드(admin 도메인)는 공개 HTTPS다. 관리 화면들은 자체 인증이 약하다. Airflow는 기본 계정이고, MLflow · Flink · Kibana는 인증이 없다. 그래서 어드민과 같은 공개 경로에 두면 노출 범위가 크게 넓어진다.

## 결정

**관리 화면은 core 노드의 `tailscale serve`로 tailnet 전용 HTTP 포트에 열고, 어드민 `/tools` 탭에는 그 주소로 가는 버튼과 상태만 둔다.**

| 화면 | tailnet 포트 | 클러스터 서비스 |
| --- | --- | --- |
| MLflow | 5050 | `mlflow:5000` |
| Airflow | 8088 | `airflow:8080` |
| Flink | 8081 | `jobmanager:8081` |
| Kibana · Kafka UI | 5601 · 8082 | `ops.enabled=true`일 때만 |

- 배포 스크립트가 helm 다음에 서비스 ClusterIP를 읽어 `tailscale serve --http=<포트>`로 연결한다. ClusterIP는 서비스가 다시 만들어지면 바뀌므로 배포마다 다시 맞춘다. 없는 서비스는 포트를 닫는다. 포트 목록은 `scripts/k8s/deploy.sh`의 `OPS_CONSOLES`와 어드민 `src/lib/ops-console.ts` 두 곳에 있고, 둘이 같아야 한다.
- 어드민 Pod에는 core의 MagicDNS 이름(`ADMIN_OPS_HOST`)만 넘긴다. 어드민은 `*.ts.net` 형식만 링크로 만든다.
- 어드민 화면의 상태는 어드민 Pod가 클러스터 안에서 각 서비스에 요청해 본 결과다. 사용자 기기에서 열리는지와는 별개다.
- tailnet의 HTTPS 인증서 기능이 꺼져 있어 HTTP로 연다. 트래픽은 WireGuard로 암호화되고, Funnel(공개)은 쓰지 않는다.

## 검토한 대안

- **port-forward 안내만 두기**: 인프라 변경이 없다. 하지만 지금의 불편(매번 터미널에서 port-forward)이 그대로 남는다.
- **어드민을 통한 프록시**: 어드민 로그인(Google)만 통과하면 어디서든 열 수 있어 가장 편하다. 하지만 인증이 약한 화면들이 공개 도메인 뒤에 놓이고, 화면마다 하위 경로 설정(MLflow static prefix, Airflow base_url)이 필요해 작업량도 크다.
- **Ingress로 공개하고 Basic Auth 걸기**: 공개 노출을 비밀번호 하나로 막는 셈이라 버렸다.

## 결과

- 2026-12-20 배포 후 tailnet 주소로 접속을 확인했다. MLflow는 200, Airflow는 302(로그인 화면), Flink는 200이었다.
- 적용하면서 막힌 점:
  - **MLflow 3의 Host 헤더 검사**: `--allowed-hosts`에 없는 호스트 이름으로 요청하면 403을 낸다. `*.ts.net*`을 추가했다.
  - **호스트 5000번 포트**: 사설 레지스트리가 쓰고 있어서 MLflow를 5050으로 옮겼다.
  - **스크립트 적용 시점**: 이 기능은 deploy.sh에 들어 있어서, 머지 직후 배포가 아니라 그다음 배포부터 적용됐다(→ 0032).
- 감수한 점:
  - tailnet 구성원은 모두 관리 화면에 들어갈 수 있다. Airflow 기본 계정(admin/admin)은 그대로다.
  - 포트 목록을 두 레포가 따로 들고 있다.
- 이후 할 일:
  - Airflow 관리자 비밀번호를 environment 레포의 값으로 바꾼다.
  - tailnet HTTPS 인증서를 켜면 `--https`로 바꾼다.
