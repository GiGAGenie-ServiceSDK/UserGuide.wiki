# 음성 필터 결과 수신 API

<h2> gigagenie.voice.onVoiceFilterMsg</h2>

<p>등록된 Keyword에 대한 수신 Event 이다. Keyword는 Keyword 설정 API를 통해 등록된 값이다. 권한을 가진 appid만 호출 가능하다.</p>
<ul>
<li>
<p>gigagenie.voice.onVoiceFilterMsg 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 하며 message에는 Keyword를 포함한 음성 인식 Text가 전달된다.</p>
<ul>
<li>message : 음성 인식 Text</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.voice.onVoiceFilterMsg=function(message){
    console.log("Received Text is "+message);
});
//promise 방식
gigagenie.voice.onVoiceFilterMsg(null).then(function(message){
    console.log("Received Text is "+message);
}).catch(function(result_cd,result_msg,message){

})
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-quiz">(GiGA Genie Quiz)</a>에서 확인 가능합니다</p>