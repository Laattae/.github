# 0042. 백그라운드 판단은 llama.cpp로 큰 MoE 모델을 디스크에서 읽어 돌리고, 모델 선택은 MLflow 별칭으로 한다

- 상태: 대체됨 → [0050](0050-retire-llamacpp-challenger.md)(12/21 야간 시험 결과로 challenger와 서버를 내림)
- 날짜: 2026-12-21
- 범위: lattae-alert(realtime), Infra(차트), MLflow 프롬프트 레지스트리
- 관련: [0041](0041-likely-reason-first-push-and-synthesis.md)

## 맥락

- **Qwen3 4B가 원인을 잘 짚지 못한다.** 2026-12-21 Qwen이 판정한 10건 중 원인 확인(CONFIRMED)은 1건이었다. 장 전 카드에서는 상승 요인에 악재 문장을 쓰는 등 방향을 헷갈렸다.
- 백그라운드 판단에는 시간 여유가 있다. 원인 확인 워커, 야간 재분석, 종합 판단, 장 전 카드가 여기에 해당한다. 그래서 **속도를 내주고 정확도를 올리는 전략**을 택한다.
- batch 노드는 e2-standard-4(4 vCPU, 16GB)다. Ollama, Airflow, MLflow, 워커와 메모리를 같이 쓴다.
- 2026-12-21에 Qwen4-35B-A3B(37GB)를 Ollama로 벤치했는데 실패했다.
  - Ollama 0.32.10 이후는 기본으로 모델 전체를 RAM에 올린다(mmap을 쓰지 않는다).
  - 그 결과 batch 노드가 약 20분 동안 NotReady가 됐고, batch 파드가 다시 만들어졌다. 그 시간에 돈 배포도 실패했다.
  - 벤치 컨테이너에 메모리 상한이 없었던 것이 직접 원인이다.
- llama.cpp는 가중치를 mmap으로 읽는다. 필요한 페이지만 디스크에서 올리고, 메모리가 부족하면 그 페이지를 비운다.
  - Qwen4-35B-A3B는 MoE라 토큰마다 약 3B 파라미터만 쓴다.
  - Unsloth GGUF는 n-gram 임베딩 표(engram, 11.5GB)를 필요한 행만 디스크에서 읽는다(`--lazy-mode on`).
  - Qwen4는 llama.cpp 본선(ggml-org/llama.cpp#33626, 2026-12-03)부터 지원한다.
- 함께 검토한 대안:
  - AirLLM: GPU 위주이고, 토큰마다 모든 레이어를 다시 읽어 MoE 이점이 없다.
  - ktransformers, PowerInfer: GPU가 필요하다.
  - 외부 API: 비용과 키 수명 문제가 있어 비교용 그림자로만 둔다.
- 사람이 정한 규칙: 모델 기능 변경은 MLflow로 관리하고 ADR을 남긴다.

## 결정

### 1. batch 노드에 llama.cpp 서버를 둔다 (Infra)
- Deployment `llamacpp`, 이미지 `ghcr.io/ggml-org/llama.cpp:server-b13559`(CPU), OpenAI 호환 `/v1/chat/completions`.
- 모델은 `unsloth/Qwen4-35B-A3B-GGUF:UD-Q2_K_XL`이다. Qwen 원본을 Unsloth가 양자화만 한 GGUF로, 파일 두 개 27.7GB다. 서버가 처음 시작할 때 PVC에 받는다.
  - 디스크 읽기가 병목이라 작은 양자화일수록 빠르다. Q2_K_XL은 전문가 가중치가 13.4GB(Q3_K_XL 16.4GB)이고, Unsloth 벤치 정확도는 원본 대비 -0.6(Q3_K_XL -1.3)으로 같은 수준이다.
  - 그래도 느리면 `UD-IQ2_XXS`(9.5GB)로 내린다. 다만 원본과 첫 답 일치율이 84%로 떨어지고, 벤치가 영어 위주라 한국어 · JSON 답에서는 손실이 더 클 수 있다.
- 옵션:
  - `--load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU`: 디스크에서 필요한 부분만 읽는다.
  - `--reasoning off`: 생각 모드를 끈다.
  - 컨텍스트 8192, 병렬 1, 스레드 2.
- **안전장치는 메모리 요청 = 상한(3Gi)이다.**
  - mmap한 가중치 페이지도 파드 cgroup에 잡힌다. 상한에 닿으면 커널은 이 파드의 페이지만 비우고 디스크에서 다시 읽는다.
  - 그래서 느려질 뿐 노드 메모리를 넘지 않는다. 12/21 사고는 이 상한이 없어서 났다.
- readinessProbe를 두지 않는다. 첫 다운로드(약 28GB)를 helm `--wait`가 기다리다 배포를 실패시키지 않게 하기 위해서다. 서버가 준비되기 전의 호출은 재시도 뒤 "원인 미확인"으로 넘어간다.

### 2. 모델 이름으로 서버를 고르고, 모델은 MLflow 별칭이 정한다 (lattae-alert)
- `llm_cause.call_llm`은 모델 이름이 `llamacpp/`로 시작하면 llama.cpp로 보낸다(예: `llamacpp/qwen4-35b-a3b`). 그 밖의 이름은 지금처럼 Ollama로 간다.
  - JSON 스키마를 강제하고 생각 모드를 끈다.
  - 대기 시간은 `LLAMACPP_TIMEOUT`(기본 1시간)이다. 응답 시간 초과는 다시 시도하지 않는다(대기열만 길어진다).
- 어떤 작업이 어떤 모델을 쓸지는 **프롬프트 champion의 `model_config.model_name`**이 정한다.

| 작업 | 프롬프트 | 바뀐 점 |
|---|---|---|
| 야간 재분석 | `lattae-cause` | 이미 별칭을 따랐다 |
| 원인 확인 워커(장중) | `lattae-cause` | `LLM_MODEL` 환경 변수 대신 champion(10분 캐시)을 쓴다 |
| 종합 판단 | `lattae-synthesis` | 프롬프트와 같은 버전의 모델을 쓴다 |
| 장 전 카드 | `lattae-premarket-group`, `lattae-premarket-stock` | 위와 같다 |

- `cause-registry prompt --model`로 다른 프롬프트도 모델을 지정해 새 버전을 등록할 수 있다.
- MLflow에 닿지 않으면 코드 기본값(`LLM_MODEL`, Ollama Qwen3 4B)으로 돈다.

### 3. 느린 모델이 실시간 경로와 장 시작을 막지 않게 한다
- **장 전 카드**: 느린 모델은 `PREMARKET_SLOW_UNTIL`(08:20) 전의 장 전 실행에만 쓴다. 그 뒤의 실행과 장중 갱신은 빠른 기본 모델로 만든다.
  - 카드는 한 번에 최대 184개(종목 162 + 그룹 22)다. 큰 모델로 다 만들 수는 없다.
  - 그래서 그룹 카드(`lattae-premarket-group`)부터 옮기는 것을 권한다.
- **야간 재분석**: Airflow 제한 시간을 2시간에서 9시간(19시~04시)으로 늘린다.
- **급변 첫 알림**(explainer, move.level)은 LLM을 쓰지 않으므로 영향이 없다.

### 4. 바꾸는 순서
1. Infra와 lattae-alert PR을 배포한다. 서버만 뜨고, 별칭이 그대로라 아무 작업도 바뀌지 않는다.
2. 모델이 다 받아졌는지 확인한다(파드 로그, `/health` 200).
3. `lattae-cause`에 `llamacpp/qwen4-35b-a3b` 버전을 **challenger**로 등록한다. 야간 재분석이 하룻밤 몇 건을 같이 돌려 MLflow `lattae-cause-nightly`에 건당 시간과 결과를 남긴다. 처음에는 `mlflow.challengerLimit`을 3 정도로 줄인다.
4. 건당 시간과 판정 결과(적중, 헛확정)를 champion과 비교한다. 나으면 champion으로 옮긴다. 되돌릴 때도 별칭 하나만 옮긴다.
5. 같은 방식으로 `lattae-synthesis`와 `lattae-premarket-group`을 옮긴다.

## 결과

- **좋은 점**
  - 16GB 노드에서 35B MoE 모델을 운영 서비스와 함께 돌릴 수 있다. 메모리 상한 덕분에 노드가 죽지 않는다.
  - 모델 교체와 되돌리기가 모두 MLflow 별칭 하나로 끝난다. 결과는 실험 기록으로 비교한다.
- **비용**
  - 디스크 약 28GB(batch 디스크 80GB 안)가 든다.
  - CPU 2코어를 Ollama와 나눠 쓴다.
  - 돈이 추가로 드는 곳은 없다.
- **위험**
  - 속도는 아직 재지 않았다. 디스크(pd-balanced, 초당 약 200MB)와 3Gi 캐시를 기준으로 추정하면 건당 수 분~수십 분이다.
  - 원인 확인 워커는 한 건에 오래 묶이므로, 장중 재확인 처리량이 시간당 몇 건으로 줄 수 있다. challenger 기록으로 확인한 뒤에 champion으로 옮긴다.
  - 서버가 준비되지 않았거나 내려가 있으면, 별칭이 llamacpp를 가리키는 동안 해당 작업은 "원인 미확인"으로 남는다. 서버를 끄기 전에 별칭부터 되돌린다.
  - 이미지 태그(`server-b13559`)는 고정해 둔다. Qwen4 지원이나 옵션 이름이 바뀌면 태그를 올리며 다시 검증한다.
