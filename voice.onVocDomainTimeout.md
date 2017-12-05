# 도메인 설정 타임아웃 Event API

<h2> gigagenie.voice.onVocDomainTimeout </h2>

[voice.setVoiceRecogDomain][4.2.14] 에서 공통 도메인 이외의 도메인 설정에 대한 유효 시간이 만료 되었음을 알려주는 이벤트이다. 공통 도메인 설정의 경우 타임아웃이벤트가 발생하지 않는다.
<ul>
<li>
<p>gigagenie.voice.onVocDomainTimeout 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 extra.flag 이 boolean으로 true가 전달된다.</p>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.voice.onVocDomainTimeout=function(extra){
    console.log("onVocDomainTimeout Occurred");
});
</code></pre>

[4.2.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setVoiceRecogDomain