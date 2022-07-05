# ~~gigagenie.init.stopBgAction~~ *(Deprecated)*

## API 설명

- **Background Action 중지 API**
- Full/Overlay ActionCode에서 실행중인 웹에서 실행중인 Background Action을 중지

<br>

## API 구조

- function stopBgAction(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 중지 성공
  - `500`: 시스템 에러
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
gigagenie.init.stopBgAction(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Background Service stopped.");
    } else {
        console.log("stopBgAction is fail.");
        console.log("result_cd: " + extra.result_cd);
    }
});
```

