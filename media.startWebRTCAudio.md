# gigagenie.media.startWebRTCAudio

## API 설명

- **WebRTC Audio 연결 API**
- `media.createChannel` 에서 생성한 channel에(`channeltype='webrtcaudio'`) WebRTC 프로토콜 기반 Audio Stream 을 연결함
- 단방향으로만 지원

<br>

## API 구조

- function startWebRTCAudio(options,callback)
- `options`
  - `sessionid`: (String, Mandatory) `media.createChannel` 에서 생성한 webrtcaudio Channel의 sessionid이다.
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
gigagenie.media.startWebRTCAudio(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("startWebRTCAudio Success..");
    } else {
        console.log("startWebRTCAudio Fail");
    }
});
```