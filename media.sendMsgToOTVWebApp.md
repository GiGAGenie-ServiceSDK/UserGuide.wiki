# gigagenie.media.sendMsgToOTVWebApp

## API 설명

- **OTV WebApp 으로 메시지 보내기 API**
- OTV 에서 동작하는 WebApp 에 메시지를 보냄
- 권한이 있는 appid 만 이용 가능함
- 메시지 수신은 [media.onOTVWebAppMsg](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onOTVWebAppMsg) 에서 콜백으로 수신함

<br>

## API 구조

- function sendMsgToOTVWebApp(options,callback)
- `options`
  - `uAppId`: (String, Madatory) 메시지를 보내고자 하는 OTV WebApp 의 appId
  - `message`: (String, Madatory) 보내고자 하는 메시지([OTV WebApp Message 정의](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix#otv-webapp-message-정의) 에 정의됨)
  - `args`: (String, Madatory) 추가 데이터
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.appid = '123123';
options.message = 'webapp.home';
gigagenie.media.sendMsgToOTVWebApp(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Send Msg Success");
    };
});
```