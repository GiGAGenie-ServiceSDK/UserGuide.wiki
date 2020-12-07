# gigagenie.voice.onVoiceFilterMsg

## API 설명

- **음성 필터 결과 수신 API**
- 등록된 Keyword에 대한 수신 Event
- Keyword는 음성 필터 설정 API(voice.setVoiceFilter)를 통해 등록된 값
- 권한을 가진 appid만 호출 가능

<br>

## API 구조

- function callback(extra)
  - `message`: (String) Keyword를 포함한 음성 인식 결과

<br>

## 사용 예시

```javascript
// callback
gigagenie.voice.onVoiceFilterMsg = function (message) {
    console.log("Received Text is " + message);
};
// promise
gigagenie.voice.onVoiceFilterMsg(null).then(function (message) {
    console.log("Received Text is " + message);
}).catch(function (result_cd, result_msg, message) {});
```