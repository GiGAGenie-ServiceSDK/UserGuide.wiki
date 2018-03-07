# OTV WebApp 메시지 수신

<h2>gigagenie.media.onOTVWebAppMsg</h2>

OTV WebApp에서 메시지를 수신한다. onOTVWebAppMsg 의 콜백함수를 구현한다.

<ul>
<li>
<p>gigagenie.media.onOTVWebAppMsg 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 하며 extra에는 다음의 값이 전달된다.</p>
<ul>
<li>extra.uAppId : 메시지를 전달한 OTV WebApp의 appid</li>
<li>

extra.message: 전달 메시지([OTV WebApp Message 정의][Appendix] 에 정의됨)</li></li><ul>
</li>
<li>extra.args : 메시지 추가 데이터</li>
</ul>
<li>
사용 예
<pre><code>
//callback 방식
gigagenie.media.onOTVWebAppMsg=function(extra){
        console.log(‘appid:’+extra.uAppId+’ message:’+extra.message+’ args:’+extra.args);
};
</code><pre>

[Appendix]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix#-otv-webapp-message-%EC%A0%95%EC%9D%98
