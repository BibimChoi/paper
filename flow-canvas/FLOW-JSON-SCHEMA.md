# Flow Canvas JSON 형식

프로그램의 한 가지 동작 흐름을 JSON 파일 하나로 쓴다. `flow-canvas.html`에서 열면 캔버스에 노드와 화살표로 그려지고 스텝 단위로 재생된다.
(한 파일에 흐름 배열을 넣어도 된다.)

## 규칙

- 글로 설명하지 않는다. 설명은 스텝의 `note` 한 줄이 전부다.
- 클래스 이름은 `nodes`에 한 번만 쓰고, 스텝에서는 짧은 `id`로 참조한다.
- `data`에는 그 스텝을 이해하는 데 필요한 핵심 필드만 넣는다. 객체 전체를 덤프하지 않는다.
- 좌표는 쓰지 않는다. 배치는 도구가 자동으로 한다.
- 스텝은 실제 실행 순서대로 쓴다. 흐름 하나에 20스텝을 넘기지 않는다.

## 필드

| 필드 | 필수 | 내용 |
|---|---|---|
| `id` | O | 흐름 식별자 |
| `title` | O | 어떤 동작의 흐름인지 한 줄 |
| `summary` | | 한 줄 요약 |
| `nodes` | O | 아래 참조 |
| `steps` | O | 아래 참조 |

### nodes

| 필드 | 필수 | 내용 |
|---|---|---|
| `id` | O | 스텝에서 참조할 짧은 id |
| `name` | O | 클래스 이름 등 화면에 보일 이름 |
| `shape` | | `rect`(기본, 클래스) / `circle`(진입점, 외부 시스템, 파일, DB 등 클래스가 아닌 것) |
| `tag` | | 노드 위에 붙는 짧은 꼬리표. 예: `interface`, `thread`, `singleton`, `외부` |

사각형 노드에는 그 클래스가 호출받은 메서드가 자동으로 나열된다.

### steps

| 필드 | 필수 | 내용 |
|---|---|---|
| `from` | O | 보내는 노드 id |
| `to` | | 받는 노드 id. 생략하면 `from`과 같음 (클래스 내부 호출) |
| `kind` | | `call`(기본) / `return` |
| `call` | O | 메서드 시그니처. `return`이면 반환 타입 |
| `data` | | 전달되거나 반환되는 핵심 데이터 (객체 또는 문자열) |
| `note` | | 이 스텝의 의미 한 줄 |
| `warn` | | 주의할 점 한 줄. 있으면 빨간색으로 표시된다 |

## 예시

```json
{
  "id": "frame_crc_error",
  "title": "CRC 오류 프레임",
  "summary": "깨진 프레임은 파서에서 버려진다.",
  "nodes": [
    {"id": "c", "name": "Controller"},
    {"id": "s", "name": "SensorReader"},
    {"id": "p", "name": "FrameParser"}
  ],
  "steps": [
    {"from": "c", "to": "s", "call": "ReadFrame()"},
    {"from": "s", "to": "c", "kind": "return", "call": "RawFrame", "data": {"len": 64, "head": "0xAA55"}},
    {"from": "c", "to": "p", "call": "Parse(const RawFrame&)", "data": {"len": 64}},
    {"from": "p", "call": "ValidateCrc(frame)", "data": "crc16 != 0x3F1C", "note": "CRC 불일치."},
    {"from": "p", "to": "c", "kind": "return", "call": "std::nullopt", "warn": "오류가 로그 없이 버려진다."}
  ]
}
```
