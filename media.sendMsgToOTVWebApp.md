# OTV WebApp 으로 메시지 보내기

<h2>gigagenie.media.sendMsgToOTVWebApp</h2>

OTV 에서 동작하는 WebApp 에 메시지를 보낸다. 권한이 있는 appid 만 이용 가능하다. 메시지 수신은 [media.onOTVWebAppMsg][4.6.16] 에서 콜백으로 수신한다. 

<ul>
<li>
<p>function setMsgToOTVWebApp(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같다.</p>
<ul>
<li>uAppId: 메시지를 보내고자 하는 OTV WebApp 의 appId</li>
<li>

message: 보내고자 하는 메시지([OTV WebApp Message 정의][Appendix] 에 정의됨)</li>
<li>args: 추가 데이터</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예 </p>
<pre><code>
//callback 방식
var options={};
options.appid=’123123’;
options.message=’webapp.home’;
gigagenie.media.sendMsgToOTVWebApp(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log(‘Send Msg Success’);
  };
});
</code><pre>

[4.6.16]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onOTVWebAppMsg
[Appendix]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix#otv-webapp-message-%EC%A0%95%EC%9D%98
