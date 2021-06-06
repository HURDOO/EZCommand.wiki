Select
==============
// 그림

문자열 입력을 받을 수 있는 EZBlockElement 입니다.

## 구조
* `문자열 type`: `string`라고 입력해주세요.
* `문자열 description`: 입력창 위에 마우스가 올려졌을 때 뜨게 될 도움말입니다. (ToolTip)
* `문자열 default` : 블록이 생성될 때 기본값으로 입력될 내용입니다.
* `boolean allowSpacing` : 띄어쓰기를 허용할지에 대한 옵션입니다.

## 예제
`/weather` 명령어의 날씨 선택 부분입니다.
```json
{
  "weather" :
  {
    "description": "폭퐁우: 비+번개",
    "type": "select",
    "args": ["맑게", "비가 오게", "폭퐁우가 몰아치게"],
    "parse": ["clear", "rain", "thunder"],
    "default": 0
  }
}
```