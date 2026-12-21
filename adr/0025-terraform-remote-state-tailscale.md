# 0025. 인프라는 Terraform으로 만들고, state는 GCS에, 접속은 Tailscale로 한다

- 상태: 승인
- 날짜: 2026-12-18
- 범위: Infra

## 맥락

클라우드를 한 번 바꿨고(→ 0022) 팀원도 인프라를 같이 다뤄야 한다. 콘솔에서 손으로 만든 리소스는 기록이 남지 않고, 지우는 것을 잊으면 과금된다. 운영 화면(Airflow · Flink · Kibana)과 SSH를 인터넷에 열고 싶지 않았다.

## 결정

- 클라우드 리소스는 모두 Terraform으로 만든다(`terraform-gcp/`). 리소스는 콘솔에서 만들지 않는다.
  - 계정 없이 검증하는 mock 테스트(`terraform test`)를 둔다. 체험 한도(vCPU 8개)를 넘는 설정은 apply 전에 막는다.
  - 서버 이미지와 cloud-init 변경은 무시해서 실수로 서버를 다시 만들지 않게 한다.
- **state는 GCS 버킷에 둔다**(버전 관리 · 잠금). 팀원은 IAM 권한만 받으면 같은 state를 쓴다. state 버킷은 Terraform이 자기 state를 둘 곳이라 gcloud로 한 번 만든다.
- 변수 파일(tfvars)과 비밀값은 environment 레포에 둔다(→ 0011).
- 접속은 Tailscale로만 한다. 22번 포트는 인터넷에 열지 않는다. 서버는 `tag:server`, GitHub Actions는 `tag:ci`로 묶고, CI는 서버 SSH만 허용한다.
- cloud-init 로그에 비밀값(Tailscale 키, k3s 토큰)이 남지 않게 그 구간에서 셸 추적을 끈다.

## 검토한 대안

- **state를 로컬 파일 · environment 레포에**: OCI 때 그렇게 했다. 동시에 apply하면 덮어쓰고 잠금이 없다.
- **22번을 내 IP에만 열기**: IP가 바뀔 때마다 고쳐야 하고 CI 러너 IP는 고정이 아니다.

## 결과

- 리소스를 처음부터 다시 만들거나 지우는 일이 명령 하나로 끝난다.
- Tailscale 재사용 키는 유출되면 기기를 계속 붙일 수 있다. 만료를 짧게 잡고, 서버가 붙은 뒤 바로 폐기한다.
- 피드 영상 버킷은 개발 PC의 네트워크 문제로 gcloud로 먼저 만들었다. 다음 apply 전에 `terraform import`로 state에 넣어야 한다.
