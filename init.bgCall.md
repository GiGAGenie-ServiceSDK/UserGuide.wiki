# ~~gigagenie.init.bgCall~~ *(Deprecated)*

## API 설명

- **Background 함수 호출 API**
- Foreground Action 에서 Background 에 등록된 gigagenie.init.onBgCall 함수를 호출함
- Background에 등록된 함수가 없으면 아무 동작도 하지 않음

<br>

## API 구조

- function bgCall(options,callback)
- `options`
  - `operation`: (String, Mandatory) 전달하려는 사용자 정의 operation
  - `parameters`: (JSONObject, Optional) 로 operation에 전달할 사용자 정의 parameter
- `result_cd`
  - `200`: 호출 성공
  - `404`: Background에서 실행 중인 action 없음
  - `500`: 시스템 에러
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.operation = "Greeting";
options.parameters = {
    myname: "Kim"
};
gigagenie.init.bgCall(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("bgCall transferred");
    };
});
```