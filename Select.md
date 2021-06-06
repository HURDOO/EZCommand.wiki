Select
==============
![select1](./img/Select_1.png)
![select2](./img/Select_2.png)

~~객관식~~ 선택형 입력을 받을 수 있는 EZBlockElement 입니다.

## 구조
* `문자열 type`: `select`라고 입력해주세요.
* `문자열 description`: 입력창 위에 마우스가 올려졌을 때 뜨게 될 도움말입니다. (ToolTip)
* `문자열[] args` : 사용자에게 보이게 될 선택 옵션들입니다.
* `문자열[] parse` : 각 옵션이 커맨드로 변환될 때 변환될 구문입니다. `args`와 동일한 순서로 입력해주세요.
* `숫자 default` : 블록이 생성될 때 기본값으로 지정될 선택 옵션의 순서앱니다. 첫번째 옵션을 0으로 해서, 두번째 옵션 1, 세번째 옵션 2... 로 카운트합니다.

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