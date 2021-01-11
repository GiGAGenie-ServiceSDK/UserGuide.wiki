# gigagenie.media.onChannelEvent

## API 설명

- **Channel 이벤트 수신 API**
- `media.createChannel` 에서 생성한 Channel의 이벤트를 수신

<br>

## API 구조

- function callback(extra) 로 구현해야 한다.
  - `extra`
    - 웹 소켓 응답을 전달([Appendix](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix) 참고)

<br>

## 사용 예시

```javascript
// callback 방식
gigagenie.media.onChannelEvent = function (result_cd, result_msg, extra) {
    console.log('onChannelEvent extra:' + JSON.stringify(extra));
    alert('onChannelEvent extra:' + JSON.stringify(extra));
};
```