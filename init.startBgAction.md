# ~~gigagenie.init.startBgAction~~ *(Deprecated)*

## API 설명

- **Background Action실행 API**
- Full/Overlay ActionCode에서 실행중인 웹에서 Background Action 을 실행
- **기존에 Background에서 중인 action이 있다면 중지되고 새로운 action이 실행됨**

<br>

## API 구조

- function startBgAction(options,callback)
- `options`
  - `actionCode`: (String, Optional) 실행할 actionCode
  - `serviceOptions`: (JSONObject, Optional) action 실행시 get parameter로 전달할 옵션
- `result_cd`
  - `200`: 성공
  - `404`: 존재하지 않는 actionCode
  - `405`: Background로 동작하는 actionCode가 아님
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.actionCode = "startBackground";
gigagenie.init.startBgAction(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Background Service Started");
    } else {
        console.log("startBgAction is fail.");
        console.log("result_cd: " + extra.result_cd);
    }
});
```

