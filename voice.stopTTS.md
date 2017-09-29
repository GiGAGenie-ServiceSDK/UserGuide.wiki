# TTS 중단 API 

<h2> gigagenie.voice.stopTTS </h2>

<p>TTS 를 중단한다. 음성인식도 중지된다.</p>
<ul>
<li>
<p>function stopTTS(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>extra 값은 null 이다.</p>
</li>
<li>result_cd에 다음의 값이 전달된다.</li>
<ul>
<li>200 : 중단 성공</li>
<li>404 : TTS, 음성인식 실행중이 아님</li>
<li>500 : 실행 오류</li>
</ul>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.voice.stopTTS(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        //do next action
    } else {
        //result_cd, result_msg 오류 전달
    };
});
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine">(GiGA Genie 구구단)</a>에서 확인 가능합니다</p>