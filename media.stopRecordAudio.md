# gigagenie.media.stopRecordAudio

## API 설명

- **음성 녹음 중지 API**
- 음성 녹음을 중지함
- 음성 녹음 중지 API는 즉시 응답하며, `media.onVoiceRecordComplete` 에 오류 이벤트를 `503`으로 전달함

<br>

## API 구조

- function stopRecordAudio(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 성공
  - `404`: 음성 녹음 요청 중이 아님
  - `500`: 시스템 Error
- `extra`
  - null

<br>

## 사용 예시

```javascript
gigagenie.media.onVoiceRecordComplete = function (result_cd, inBuffer) {
    if (result_cd === 200) {
        console.log("recording success");
    } else if (result_cd === 503) {
        console.log("recording interruppted");
    } else console.log("recording fail:" + result_cd);
};
gigagenie.media.stopRecordAudio(null, function (result_cd, result_msg, extra) {
    console.log(result_cd);
});
```