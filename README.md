# AI 에이전트 논문 정리

세미나용 슬라이드 덱입니다. **HTML 파일 하나만 받아서 브라우저로 열면 그대로 돌아갑니다.**

| 논문 | 슬라이드 | 대본 | 원문 |
|---|---|---|---|
| **멀티에이전트 우위라는 착각** | [illusion-of-multi-agent.html](papers/illusion-of-multi-agent.html) | [대본](papers/illusion-of-multi-agent-script.txt) | [arXiv:2606.13003](https://arxiv.org/abs/2606.13003) |
| **모델 말고 하네스를 고쳐라** | [harness-fix.html](papers/harness-fix.html) | [대본](papers/harness-fix-script.txt) | [arXiv:2606.06324](https://arxiv.org/abs/2606.06324) |

## 보는 법

| 키 | 동작 |
|---|---|
| `→` `Space` | 다음 슬라이드 |
| `←` | 이전 슬라이드 |
| `O` | 목차 (클릭해서 점프) |
| `F` | 전체화면 |

`Ctrl+P` 로 인쇄하면 **슬라이드 한 장이 한 페이지**로 나옵니다.

외부 의존성이 없습니다. 스타일·스크립트·차트가 전부 파일 안에 들어 있습니다. 인터넷이 없으면 본문 글꼴만 시스템 기본으로 바뀌고 레이아웃은 그대로입니다.

## 구성

두 덱 모두 같은 흐름입니다 — **목적 → 전제 → 무엇을 물었나 → 실험 설계 → 결과 → 결론과 한계**.

대본(`-script.txt`)에는 슬라이드마다 화면에 없는 말할 내용이 들어 있습니다.

## 차트에 대해

- **실측값** — 원문에 숫자가 명시된 것 (Expert-MAS 57→96.5%, HarnessFix +6.3~18.4% 등)
- **형태 재구성** — 곡선의 모양만 옮긴 개념도. 해당 그림 안에 그렇게 표기해두었습니다

정확한 좌표가 필요하면 원 논문을 보셔야 합니다.

## Flow Canvas

논문 자료와 별개로, C++ 프로그램 구조를 캔버스에서 설명하는 도구입니다.

| 파일 | 내용 |
|---|---|
| [flow-canvas.html](flow-canvas/flow-canvas.html) | 클래스를 사각형·원 노드로 놓고, 호출과 데이터 전달을 스텝 단위 애니메이션으로 재생합니다. 브라우저로 열면 샘플이 바로 나옵니다. |
| [FLOW-JSON-SCHEMA.md](flow-canvas/FLOW-JSON-SCHEMA.md) | AI가 흐름을 써 내는 JSON 형식입니다. |

`→` `←` 로 스텝을 넘기고, 노드는 드래그로 옮길 수 있습니다. JSON 파일을 끌어다 놓으면 그 흐름이 열립니다.
