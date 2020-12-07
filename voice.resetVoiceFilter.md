# gigagenie.voice.resetVoiceFilter

## API 설명

- **음성 필터 삭제 API**
- 음성 필터 설정를 초기화
- 권한을 가진 appid만 호출 가능

<br>

## API 구조

- gigagenie.voice.resetVoiceFilter
- `options`
  - null
- `result_cd`
  - `200`: 성공
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback
var options = {};
gigagenie.voice.resetVoiceFilter(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Reset Keyword");
    };
});
// promise
var options = {};
gigagenie.voice.resetVoiceFilter(options).then(function (extra) {
    console.log("Reset Keyword");
}).catch(function (result_cd, result_msg, extra) {});
```