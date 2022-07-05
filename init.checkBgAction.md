# ~~gigagenie.init.checkBgAction~~ *(Deprecated)*

## API 설명

- **Background Action 확인 API**
- Full/Overlay ActionCode에서 현재 실행 중인 Background Action을 조회

<br>

## API 구조

- function checkBgAction(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 조회 성공
  - `404`: Background에서 실행중인 서비스 없음
  - `500`: 시스템 에러
- `extra`
  - `actionCode`: Background에서 실행 중인 actionCode

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
gigagenie.init.checkBgAction(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("actionCode: " + extra.actionCode);
    } else {
        console.log("result_cd: " + extra.result_cd);
    }
});
```