# gigagenie.media.stopWebRTCAudio

## API 설명

- **WebRTC Audio 연결 해제 API**
- `media.startWebRTCAudio` 에서 생성한 webrtcaudio 연결을 해제함

<br>

## API 구조

- function stopWebRTCAudio(options,callback)
- `options`
  - `sessionid`: (String, Mandatory) `media.createChannel` 에서 생성한 webrtcaudio Channel의 sessionid
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.sessionid = 'createchannelsessionid';
gigagenie.media.stopWebRTCAudio(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("stopWebRTCAudio Success..");
    } else {
        console.log("stopWebRTCAudio Fail");
    }
});
```