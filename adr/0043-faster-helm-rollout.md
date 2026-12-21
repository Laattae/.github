# 0043. 배포 대기를 줄인다: 워커는 바로 끝나고, Airflow는 이미지가 바뀌어도 다시 뜨지 않는다

- 상태: 제안(Infra, lattae-alert `feat/faster-rollout` 리뷰 중)
- 날짜: 2026-12-21
- 범위: Infra(차트, deploy 워크플로), lattae-alert(realtime 진입점, Airflow DAG)
- 관련: [0039](0039-build-images-in-github-actions.md)

## 맥락

- 이미지 빌드를 GitHub Actions로 옮긴 뒤(0039) 빌드 단계가 크게 줄었다.
  - 서버 빌드(12/20~21 오전): 230~430초, 전체 빌드 975초.
  - Actions 빌드: 보통 50~190초.
  - 줄어든 이유는 세 가지다. 운영 노드의 CPU · 디스크를 같이 쓰지 않는다. 내용 기반 태그라 바뀐 이미지만 빌드한다. 레이어 캐시가 Actions 캐시에 남는다.
- 이제 남은 큰 시간은 두 가지다.
  - Helm `--wait`: 보통 100~180초.
  - Actions 러너 디스크 정리: 114초. 빌드(56초)보다 길었다.
- 2026-12-21 14:04 배포의 파드별 기록(Helm 111초):

| 파드 | 생성 시각 | 생성 → Ready |
|---|---|---|
| core 워커, alert-web | 14:04:30 | 6~16초 |
| cause-worker, premarket | 14:05:04 (34초 늦음) | 7초 |
| airflow | 14:05:04 (34초 늦음) | 72초 |

- 원인 1. **워커가 SIGTERM을 무시했다.**
  - 컨테이너에서 python이 PID 1이면, 처리기가 없는 SIGTERM은 무시된다.
  - 그래서 기본 유예시간 30초를 다 기다린 뒤 강제 종료됐다.
  - 워커는 Recreate(컨슈머 그룹에 하나만)라, 이전 파드가 끝나야 새 파드가 뜬다.
- 원인 2. **Airflow가 이미지가 바뀔 때마다 다시 떴다.**
  - 작업 이미지 태그(py · spark · alert)가 Airflow 파드의 환경 변수였다.
  - 그래서 realtime 코드만 바뀌어도 파드 템플릿이 바뀌고 Airflow가 재시작됐다.
  - 기동(DB 점검, standalone)과 준비 검사(지연 60초, 간격 20초) 때문에 72초가 걸렸다.

## 결정

1. **진입점(`python -m lattae_rt`)에 기본 SIGTERM 처리기를 건다.**
   - 처리기는 `sys.exit(0)`이라 `finally` 블록은 실행된다.
   - Kafka 컨슈머는 지금처럼 자기 처리기(`Stopper`)로 덮어써서, 커밋한 뒤 close한다.
   - 차트의 워커 `terminationGracePeriodSeconds`는 10초로 줄인다. 처리는 at-least-once이고 쓰기는 멱등이라, 끊겨도 중복 데이터가 생기지 않는다.
2. **Airflow 작업 이미지 태그는 ConfigMap `airflow-images`(`images.json`)로 넘긴다.**
   - 이 ConfigMap은 디렉터리로 붙인다(`/opt/lattae/images`). 그러면 kubelet이 파일을 갱신하고(1분 안팎), DAG가 다음 파싱(30초)에 읽는다.
   - DAGs 폴더 밖에 두므로, ConfigMap의 `..data` 심볼릭 링크를 Airflow가 스캔하지 않는다.
   - 파일이 없으면 예전처럼 환경 변수를 읽는다(docker compose).
   - DAG 파일 자체가 바뀔 때는 지금처럼 `checksum/dags`로 다시 뜬다.
3. **Airflow 준비 검사를 지연 15초, 간격 10초로 바꾼다.** 준비 검사 실패는 재시작을 일으키지 않으므로 긴 지연이 필요 없다.
4. **러너 디스크 정리는 백그라운드로 돌린다.**
   - 인증과 buildx 준비와 겹쳐서 진행한다.
   - 빌드 직전에 남은 공간이 12GB 미만이고 아직 지우는 중일 때만 기다린다. 빌드는 이미지마다 로컬 캐시를 비우므로 한 이미지 분량만 있으면 된다.

## 결과

- 예상(아직 재지 않음):
  - Recreate 워커 배포에서 약 30초가 줄어든다.
  - realtime 코드만 바뀐 배포에서는 Airflow 재시작(약 70초)이 빠진다.
  - Actions 디스크 정리 약 100초가 다른 단계와 겹친다.
- 측정: 배포 기록(`deploy-runs`)의 단계별 시간과 파드 생성 → Ready 시간으로, 적용 전후를 비교한다.
- 위험
  - 이미지 태그가 바뀐 직후 1분 안팎은 Airflow가 이전 태그로 작업을 띄울 수 있다. 야간 배치(16 · 18 · 19시)와 배포 시각이 겹칠 때만 해당한다.
  - lattae-alert와 Infra를 함께 배포해야 한다. Infra만 먼저 나가면 DAG가 환경 변수를 찾지 못해 기본 이미지(`lattae-rt/*:latest`)로 작업을 띄운다. 그래서 lattae-alert를 먼저 머지한다.
