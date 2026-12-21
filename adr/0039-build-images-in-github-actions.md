# 0039. 운영 이미지는 GitHub Actions에서 빌드해 Artifact Registry에 올린다

- 상태: 승인(Infra#21, #22. 2026-12-21 적용)
- 날짜: 2026-12-21
- 범위: Infra(terraform-gcp, 배포 워크플로, deploy.sh, 차트)
- 번호: 처음에 0037로 올렸으나 서버 사이드 추천 ADR이 먼저 0037을 써서 0039로 옮겼다(Infra#28이 코드 참조를 바꾼다)

## 맥락

배포는 core 노드에서 이미지 11개를 빌드하고, 노드 안 레지스트리(`localhost:5000`, PVC)에 올린 뒤 helm upgrade를 했다. 2026-12-21에 core 디스크(58GB)를 재 보니 40GB를 쓰고 있었다.

| 항목 | 용량 | 비고 |
| --- | --- | --- |
| 노드 레지스트리 PVC | 9.4GB | 옛 태그를 지우지 않아 계속 쌓인다 |
| Docker 빌드 캐시 | 8.5GB | 상한 8GB(→ 0030) |
| containerd(파드가 받아 둔 이미지) | 13GB | kubelet 이미지 GC가 관리한다 |
| 데이터(Postgres, Kafka, ES, 피드 미디어) | 약 1.6GB | |

빌드 관련만 약 18GB다. 디스크 압박으로 파드가 쫓겨난 일(0030)이 있었고, 빌드하는 동안 core CPU가 100%까지 올랐다(0036). 레포에 커밋이 하나만 생겨도 태그가 레포 커밋 해시라, 배포마다 이미지 11개를 다시 빌드했다(0034, 빌드 425초).

## 결정

- **빌드는 GitHub Actions에서 한다.** 배포 워크플로의 `images` 잡이 레포 8개를 받아 `scripts/ci/build-images.sh`를 실행하고, 서버는 태그만 받아 helm upgrade를 한다.
- **레지스트리는 GCP Artifact Registry다**(서울, Docker, `terraform-gcp/registry.tf`).
  - 노드와 같은 리전이라 받는 트래픽이 무료다.
  - 정리 정책: 태그 없는 레이어는 1일, 30일 지난 버전은 삭제. 이미지마다 최근 10개는 남긴다.
- **태그는 내용 기반이다.**
  - 빌드 컨텍스트 트리 해시와 Dockerfile 해시로 정한다. 웹앱은 VITE 값 해시를 더한다.
  - 레지스트리에 같은 태그가 있으면 빌드하지 않는다. 그래서 바뀐 이미지만 빌드한다.
  - 레이어 캐시는 Actions 캐시(type=gha)에 둔다.
- **키 파일은 만들지 않는다.**
  - GitHub → GCP: Workload Identity Federation을 쓴다. `Laattae/Infra`의 `refs/heads/main`만 `lattae-ci`(저장소 쓰기)를 빌린다.
  - 클러스터 → 레지스트리: 노드 서비스 계정(읽기)의 메타데이터 토큰으로 `registry-auth` Secret을 만든다.
    - 배포 때 deploy.sh가 처음 만들고, 이후 CronJob이 20분마다 갱신한다. 토큰 수명은 1시간이다.
    - 모든 워크로드에 `imagePullSecrets`를 붙인다. Airflow가 띄우는 파드 때문에 `default` 서비스 계정에도 붙인다.
    - CronJob 권한은 그 Secret과 `default` SA의 get·patch뿐이다.
- **이미지에 런타임 비밀값을 넣지 않는다.** 웹앱의 VITE 공개 값만 빌드에 쓴다. 서버 빌드는 environment 전체를 각 레포에 복사한 뒤 빌드했다.
- **전환은 변수로 켠다.** Infra 레포 Actions 변수 `IMAGE_REGISTRY`가 없으면 예전처럼 서버에서 빌드한다. 확인한 뒤 노드 레지스트리를 내린다.

## 검토한 대안

- **서버 빌드를 유지하고 정리만 강화**(노드 레지스트리 옛 태그 GC, 캐시 상한 축소): 9GB 정도는 바로 돌아온다. 하지만 빌드 중 CPU 경합이 남고, 운영 노드가 빌드 도구(Docker, 빌드 캐시)를 계속 들고 있어야 한다.
- **GHCR(GitHub Packages)**: 설정은 간단하다. 하지만 비공개 패키지는 무료 저장 500MB를 넘고, GCP에서 받는 트래픽이 과금된다.
- **kubelet 이미지 인증 플러그인(auth-provider-gcp)**: Secret 갱신이 필요 없다. 하지만 k3s에 별도 바이너리와 kubelet 인자를 넣어야 하고, 노드를 다시 만들 때 cloud-init도 바꿔야 한다. CronJob 하나가 더 단순하다.
- **노드 registries.yaml에 인증**: 토큰이 1시간이라 갱신할 때마다 k3s를 재시작해야 한다.

## 결과

- 예상
  - core 디스크 약 18GB 회수(노드 레지스트리를 내린 뒤)
  - 빌드 중 core CPU 경합 사라짐
  - 바뀐 이미지만 빌드
  - 이미지 버전이 레지스트리에 남아 되돌리기가 쉬워짐
- 비용
  - Artifact Registry: 몇 GB 수준이면 월 1달러 안팎
  - Actions 사용 시간: Infra가 비공개 레포라 조직 무료 한도(월 2,000분) 안에서 써야 한다. 바뀐 이미지만 빌드하므로 배포 한 번에 몇 분일 것으로 본다. 첫 배포는 11개를 모두 빌드한다. 실제 사용량은 전환 후 잰다.
- 남은 일
  1. ~~#21 머지 후 `terraform apply`~~ (완료)
  2. ~~Actions 변수 3개와 `CI_REPO_TOKEN` 등록~~ (완료)
  3. ~~첫 배포에서 Actions 빌드, 파드의 메타데이터 토큰 받기, AR 이미지 받기 확인~~ (완료, 아래 적용 결과)
  4. 노드 레지스트리 제거, 서버의 Docker 빌드 캐시 정리(별도 PR)
  5. ~~두 번째 배포부터 "바뀐 이미지만 빌드"되는지 확인~~ (완료: 2026-12-21 원인 확인 워커 배포에서 `images` 잡 2분 36초, 첫 빌드는 17분 30초) · Actions 사용 시간은 월말에 본다

## 적용 결과 (2026-12-21, run 50732205727)

- WIF 인증, 이미지 11개 빌드, Artifact Registry push가 모두 성공했다.
  - `images` 잡: 17분 30초. 첫 실행이라 11개를 모두 빌드했다.
- 서버 배포 단계는 빌드 없이 2분 56초에 끝났다. 서버 빌드 때는 배포 한 번에 약 8분이 걸렸다(0034).
- 모든 워크로드(Deployment, StatefulSet 16개)가 Artifact Registry 이미지로 떴다. 받기에 실패한 파드는 없었다.
- `registry-auth` CronJob을 한 번 수동으로 실행했다.
  - 파드에서 노드 메타데이터 토큰을 받아 Secret을 갱신하는 것까지 확인했다.
  - `default` SA에도 `imagePullSecrets`가 붙었다.
- core 디스크는 75%다(58GB 중 43GB). 새 이미지를 받은 데다, 노드 레지스트리(9.4GB)와 빌드 캐시가 아직 남아 있어서다. 노드 레지스트리를 걷어내면 회수된다(남은 일 4).

