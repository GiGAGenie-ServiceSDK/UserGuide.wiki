# gigagenie.media.showSoftKeyboard

## API 설명

- **소프트 키보드 표시 API**
- 화면에 소프트키보드를 표시함

<br>

## API 구조

- function showSoftKeyboard(options,callback)
- `options`
  - `showFlag`: (Boolean, Mandatory) Softkeyboard 표시 여부
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra`
  - `authResult`: (String) 인증 결과가 전달된다.

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.showFlag = true;
gigagenie.media.showSoftKeyboard(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("showSoftKeyboard Success..");
    } else {
        console.log("showSoftKeyboard Fail");
    }
});
```