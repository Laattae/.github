# 0032. 서버 배포의 함정: 스크립트 적용 시점, 서버 체크아웃 직접 수정, PVC에 남는 상태 파일, 배포 중 체크아웃 변경

- 상태: 승인
- 날짜: 2026-12-20
- 범위: Infra

## 맥락

운영 배포는 GitHub Actions에서 Tailscale로 core에 SSH로 들어가 `/opt/lattae/Infra/scripts/k8s/deploy.sh`를 실행한다. 스크립트는 각 레포의 main을 받아 빌드하고, helm `--wait`로 올린다(→ 0024). 2026-12-20 하루 동안 PR을 연달아 머지하며 배포를 여러 번 돌렸고, 이 구조에서 생기는 문제가 세 번 드러났고, 다음 날 하나가 더 드러났다.

1. **deploy.sh를 고쳐도 그 배포에는 적용되지 않는다.** 스크립트는 자기 자신도 `git pull`로 바뀔 수 있어서, 전체를 함수로 감싸 다 읽은 뒤 실행한다. 그래서 pull로 받은 새 deploy.sh는 **그다음 배포부터** 쓰인다.
   - 추천 서비스 PR(Infra#8)을 머지한 직후 배포에서 recommend 이미지가 빌드되지 않았다. Pod는 없는 `latest` 태그를 받으려다 ImagePullBackOff에 빠졌고, helm 진행 기한 초과로 배포가 실패했다.
   - 빌드 부산물 정리(Infra#11, → 0030)와 관리 화면 연결(Infra#13, → 0031)도 머지 직후 배포에서는 돌지 않았다.
2. **서버의 체크아웃을 직접 고치면 배포가 막힌다.** 누군가 `/opt/lattae/environment/Infra/deploy/.env`에 서버에서 바로 키를 넣었다. 다음 배포의 `git merge --ff-only`가 "local changes would be overwritten"으로 멈췄다(Infra#14 배포 실패).
3. **PVC에 남은 상태 파일이 새 Pod를 망가뜨린다.** Airflow는 `AIRFLOW_HOME`이 PVC다. 이전 Pod가 남긴 `airflow-webserver.pid`가 재시작 후에도 남아 있었다. 새 컨테이너의 다른 프로세스가 같은 PID를 받자 webserver가 "이미 실행 중"이라고 보고 종료했다. 8080이 뜨지 않아 helm `--wait`가 시간 초과로 배포를 실패시켰다. 그 전 배포들은 PID가 우연히 겹치지 않아 통과했다.

4. **배포 도중 서버 체크아웃을 다른 브랜치로 바꾸면 그 배포가 깨진다.** 2026-12-21 01:00 KST 배포(어드민 배포 버튼)가 Infra main으로 이미지 빌드를 시작했다. 2분 뒤, 다른 tailnet 기기의 SSH 세션에서 `/opt/lattae/Infra`를 예전 `feat/gcp-k3s` 브랜치로 바꿨다(서버 reflog). 01:06에 recommend 이미지를 빌드할 차례가 됐을 때, 그 브랜치에는 `deploy/recommend.Dockerfile`이 없어서 빌드가 실패했다. helm 단계 전이라 운영은 이전 버전 그대로였다.

## 결정

- **배포 워크플로가 deploy.sh를 실행하기 전에 Infra main을 먼저 받는다**(Infra#15). 워크플로 파일은 실행 시점의 main 버전이 바로 쓰이므로, deploy.sh를 고친 PR도 머지 직후 배포부터 적용된다. 같은 단계에서 `/opt/lattae/*` 체크아웃의 내용 수정을 검사한다. 수정이 있으면 레포와 파일 이름만 알리고 멈춘다. 서버 Infra에 권한만 바뀐 파일이 있어 권한 변경은 무시한다.
- **서버의 `/opt/lattae/*` 체크아웃은 배포 스크립트만 쓴다.** 키와 설정은 environment 레포에 커밋 · 푸시하고 배포한다(→ 0011). 서버에서 고친 흔적을 발견하면 원격 main과 키별로 비교한다. 같으면 서버 쪽 수정을 버리고, 다르면 environment 레포로 옮긴 뒤 버린다.
- **서버에서 손으로 작업할 때는 `/opt/lattae` 밖에 따로 clone해서 쓴다.** `/opt/lattae`의 브랜치를 바꾸면 진행 중이거나 다음 배포가 그 상태를 그대로 쓴다. 다음 배포의 워크플로는 Infra를 main으로 되돌린다. 그래서 거기서 하던 작업도 함께 사라진다.
- **PVC를 홈으로 쓰는 컨테이너는 시작할 때 이전 실행의 pid · lock 파일을 지운다.** Airflow는 시작 명령 맨 앞에서 `airflow-*.pid`를 지운다(Infra#10). Deployment 전략이 Recreate라 이전 Pod는 이미 종료된 뒤다.

## 검토한 대안

- **deploy.sh를 함수로 감싸지 않고 바로 실행**: 실행 중에 pull로 파일이 바뀌면 bash가 바뀐 파일의 중간부터 읽어 예측할 수 없게 동작한다. 지금 구조가 맞고, 적용 시점만 앞당기면 된다.
- **서버 체크아웃 직접 수정을 허용하고 배포 때 `git stash`**: 서버에만 있는 값이 조용히 사라지거나 남는다. "main이 진실의 원천"(Infra README)과 맞지 않는다.
- **Airflow pid 문제는 Pod를 손으로 재시작**: 같은 확률로 다시 생기고, 운영을 kubectl로 직접 고치지 않는다는 원칙과도 맞지 않는다.

## 결과

- Airflow는 pid 파일 정리 후 배포마다 정상 기동한다.
- environment 체크아웃은 원격 main과 키 · 값이 같은 것을 확인한 뒤 되돌렸고, 배포가 다시 통과했다.
- recommend, 디스크 정리, 관리 화면 연결은 모두 한 번 더 배포한 뒤에 적용을 확인했다.
- Infra#15 머지 후 첫 배포에서 서버 검사를 통과했고, Infra main을 먼저 받아 그 버전의 deploy.sh로 실행한 것을 로그에서 확인했다.
- 이후 할 일:
  - 배포 중 잠금(`flock`)을 걸고, 빌드 · helm 직전에 각 레포 HEAD가 시작 때와 같은지 확인한다. 바뀌었으면 원인을 알리고 바로 멈춘다(4번).
  - 디스크 압박 때 쫓겨난 Pod 기록(Evicted, ContainerStatusUnknown)은 kubelet이 자동으로 지우지 않는다. 정리 Job이 필요한지 본다.
