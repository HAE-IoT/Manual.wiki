SPLIT [노드명]
============== 

## 1. Description [노드 설명]
메세지를 메세지열로 분할합니다.

## 2-1. Input [입력 형식]

@msg.payload : object | string | Array | Buffer

msg.payload 타입에 의해 노드의 동작이 다릅니다.
- string/buffer: 지정된 문자열 (기본값: \n), 버퍼열, 혹은 고정된 길이에 의해 메세지를 분할합니다.
- Array - 메세지을 배열요소마다 혹은 고정된 길이의 배열로 분할합니다.
- Object - 키/값의 각 조합에 대해 메세지를 송신합니다.

## 2-1. Output [출력 형식]
@parts : object

-- 원래 메세지를 어떻게 분할했는지에 관한 정보를 이 프로퍼티에 유지합니다. 예를 들면, join노드에 전하여, 메세지열을 하나의 메세지로 재구성할 수 있습니다. parts프로퍼티는 다음 프로퍼티를 포함합니다.

- @parts.id - 메세지그룹의 식별자
- @parts.index - 그룹 내의 위치
- @parts.count - 이미 알고 있는 경우, 그룹 내의 메세지수를 설정. 아래의 '스트림모드'를 참조
- @parts.type - 메세지 타입 - 문자열/배열/오브젝트/버퍼
- @parts.ch - 문자열 혹은 버퍼인 경우, 메세지를 분할하기 위해 사용한 문자열 혹은 바이트배열
- @parts.key - 오브젝트인 경우, 메세지가 생성된 부분의 키. 노드의 설정에 의해 키를 msg.topic등 다른 메세지프로퍼티로 복사할 수도 있습니다.
- @parts.len - 메세지를 고정된 길이로 분할한 경우의 길이.

## 3. Detail [상세 설명]
이 노드는, 메세지열을 구성하는 메세지에 대해 공통 처리를 수행하고, join노드에서 하나의 메세지로 정리하는 플로우를 작성할 때에 유용합니다.
msg.parts프로퍼티를 사용하여 원래의 메세지와 메세지열과의 대응관계를 기억합니다.

@ 스트림모드
이 노드는 메세지열을 재구성하여 송신할 때에도 유용합니다. 예를 들면, 줄 바꿈 마지막의 커맨드를 송신하는 시리얼 디바이스에서는, 메세지의 마지막 커맨드부분이 끊어진 메세지를 송출하는 경우가 있습니다. '스트림모드'를 사용하여, 완결된 개별 커맨드에 메세지를 분할할 수 있습니다. 입력메세지 마지막에 미완성 부분이 있는 경우, split노드는 미완성부분을 기억하고, 다음에 수신한 메세지 앞부분에 추가합니다.

이 모드에서 처리할 때에는, 메세지 수를 미리 알 수 없기 때문에, msg.parts.count프로퍼티는 설정되지 않습니다. 따라서, join노드의 '자동모드'와 조합할 수 없습니다.

## 4. Sample Flow [샘플 플로우: Opional
```
[
    {
        "id": "888afe20.8aa08",
        "type": "split",
        "z": "5615abf0.848424",
        "name": "",
        "splt": ",",
        "spltType": "str",
        "arraySplt": 1,
        "arraySpltType": "len",
        "stream": false,
        "addname": "",
        "x": 520,
        "y": 500,
        "wires": [
            [
                "44b30963.a8a468"
            ]
        ]
    },
    {
        "id": "6b6e88fb.32ebd8",
        "type": "inject",
        "z": "5615abf0.848424",
        "name": "Inject",
        "props": [
            {
                "p": "payload"
            },
            {
                "p": "topic",
                "vt": "str"
            }
        ],
        "repeat": "",
        "crontab": "",
        "once": false,
        "onceDelay": 0.1,
        "topic": "",
        "payload": "Hello, Hi, 안녕하세요, 반갑습니다",
        "payloadType": "str",
        "x": 310,
        "y": 500,
        "wires": [
            [
                "888afe20.8aa08"
            ]
        ]
    },
    {
        "id": "44b30963.a8a468",
        "type": "debug",
        "z": "5615abf0.848424",
        "name": "",
        "active": true,
        "tosidebar": true,
        "console": false,
        "tostatus": false,
        "complete": "true",
        "targetType": "full",
        "statusVal": "",
        "statusType": "auto",
        "x": 690,
        "y": 500,
        "wires": []
    }
]]
