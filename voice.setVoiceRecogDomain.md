# 음성인식 도메인 설정 API

<h2> gigagenie.voice.setVoiceRecogDomain </h2>

기가지니의 음성인식을 위한 도메인을 설정한다. 앱이 다시 시작되거나, 로드되는 페이지가 바뀔 경우 그리고 5분이 지나면 공통으로 초기화 된다. 특정 시간이 지나서 초기화 되는 경우 [voice.onVocDomainTimeout][4.2.15] 이 발생한다.
<ul>
<li>
<p>function setVoiceRecogDomain</p>
</li>
<li>
options는 다음과 같이 설정한다.
<ul>
<li>
<p>options.domainCode : Number, Mandatory 다음의 값을 가진다.</p>
<ul>
<li>options.domainCode = 0 : 공통</li>
<li>options.domainCode = 1 : 금융</li>
<li>options.domainCode = 2 : 비밀번호</li>
<li>options.domainCode = 3 : 전화번호 </li>
</ul>
</li>
</ul>
<li>
<p>result_cd에 다음의 값이 전달된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 에러</li>
</ul>
</li>
</li>
<li>Extra는 null이다.</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.domainCode=1;
gigagenie.voice.setVoiceRecogDomain(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log("Keyword setting is success.");
    };
});
</code></pre>

[4.2.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVocDomainTimeout