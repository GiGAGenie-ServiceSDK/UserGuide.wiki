# gigagenie.voice.stopTTS

## API 설명

- **TTS 중단 API**
- TTS와 음성 인식 모두를 중지시킴

<br>

## API 구조

- function stopTTS(options,callback)
- `options`
  - null
- `extra`
  - null
- `result_cd`
  - `200`: 중단 성공
  - `404`: TTS, 음성인식 실행 중이 아님
  - `500`: 실행 오류

<br>

## 사용 예시

```javascript
// callback
gigagenie.voice.stopTTS(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        //do next action
    } else {
        //result_cd, result_msg 오류 전달
    };
});
```

활용 예제는 [(GiGA Genie 구구단)](https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine)에서 확인 가능합니다.