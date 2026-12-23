# 0027. 원인 설명 LLM은 batch 노드의 CPU에서 돌린다

- 상태: 승인
- 날짜: 2026-12-18
- 범위: Infra, lattae-alert

## 먼저 읽기: 아래 결정에서 바뀐 것 (2026-12-23 확인)

- **Ollama 프롬프트 캐시를 1.5GB로 묶었다**(Infra#41). 하루에 15번 재시작했고 마지막은 메모리 초과였다. 캐시 상한 기본값(8GB)이 컨테이너 상한(6GB)보다 컸다.
- 큰 모델(Qwen4 35B) 시험은 접었고([0050](0050-retire-llamacpp-challenger.md)), 지금도 `qwen3:4b-instruct`를 쓴다.
- LLM은 explainer가 아니라 장 전 카드와 사건 그래프 워커가 부른다([0041](0041-likely-reason-first-push-and-synthesis.md), [0053](0053-event-graph-for-cause.md)). Ollama가 한 번에 하나만 처리하므로 다른 LLM 작업은 줄였다.
- 외부 API를 쓰지 않는다는 원칙에 예외가 하나 있다. 장 전 카드의 비교용 그림자 카드다([0041](0041-likely-reason-first-push-and-synthesis.md)).

## 맥락

급변 원인 설명은 종목명 매칭 후보를 Qwen(`lattae_rt.llm_cause`)에 넘겨 판정한다. 비용 0원이 원칙이라 유료 GPU, 관리형 LLM 서비스, 외부 LLM API는 쓰지 않는다. GCP 체험 계정은 GPU를 쓸 수 없다. 개발 PC에는 GTX 1060 6GB가 있다.

## 결정

- Ollama를 batch 노드에 올리고 CPU로 돌린다(→ 0023). CPU 3코어 · 메모리 6GB 상한, 요청은 한 번에 한 건.
- 모델은 `qwen3:4b-instruct`다. 기본 `qwen3:4b`는 생각(thinking) 모드라 느리다.
- 호출은 연결 실패 · 타임아웃 · 5xx일 때 세 번까지 다시 시도하고, 그래도 안 되면 "원인 미확인"으로 처리한다(→ 0005).
- 알림이 2단계라서 급변 푸시는 바로 나가고, "원인 확인" 푸시만 LLM이 끝난 뒤에 나간다.

## 검토한 대안

- **개발 PC(GPU)에서 돌리고 Tailscale로 결과만 받기**: GPU라 빠르고 서버 메모리를 아낀다. 하지만 PC가 켜져 있어야 하고, 개발 PC의 메모리 · 네트워크 상태가 서비스 품질이 된다(이번 작업 중에도 PC 문제로 작업이 여러 번 끊겼다).
- **서버에 LLM을 같이 올린 32GB 한 대**: [0023](0023-two-nodes-core-batch.md)에서 나누기로 했다.
- **유료 GPU · 관리형 LLM · 외부 API**: 비용 원칙에 맞지 않는다.

## 결과

- 예상 속도는 건당 30초~1분 반이다(개발 PC CPU 5건 중앙값 39초).
- batch가 죽어도 원인은 "미확인"으로 남고 급변 알림은 나간다.
- `explainer.py`는 아직 `llm_cause`를 부르지 않는다. 연결하면 batch 노드의 Ollama를 그대로 쓴다.
