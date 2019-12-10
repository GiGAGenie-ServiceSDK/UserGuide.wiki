# OTV WebApp 으로 메시지 보내기

## gigagenie.media.sendMsgToOTVWebApp

OTV 에서 동작하는 WebApp 에 메시지를 보낸다. 권한이 있는 appid 만 이용 가능하다. 메시지 수신은 [media.onOTVWebAppMsg](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onOTVWebAppMsg) 에서 콜백으로 수신한다.

- function sendMsgToOTVWebApp(options,callback)

- options 은 다음과 같다.

  - uAppId: 메시지를 보내고자 하는 OTV WebApp 의 appId
  - message: 보내고자 하는 메시지([OTV WebApp Message 정의](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix#otv-webapp-message-정의) 에 정의됨)
  - args: 추가 데이터

- result_cd 는 다음과 같이 정의된다.

  - 200: 성공
  - 500: 시스템 Error

- 사용 예

  ```
  //callback 방식
  var options={};
  options.appid=’123123’;
  options.message=’webapp.home’;
  gigagenie.media.sendMsgToOTVWebApp(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
      console.log(‘Send Msg Success’);
    };
  });
  ```