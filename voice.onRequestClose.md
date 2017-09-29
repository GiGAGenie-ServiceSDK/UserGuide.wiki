# 서비스종료수신 API 

<h2> gigagenie.voice.onRequestClose </h2>

<p>음성명령(종료, 닫기 발화에 따른)과, 리모컨 나가기 키 클릭시 서비스 종료 이벤트를
전달한다. onRequestClose 콜백에서 종료 처리를 할 경우 마지막에
gigagenie.voice.svcFinished 를 호출해 줘야 한다.</p>
<ul>
<li>
<p>gigagenie.voice.onRequestClose 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback() 로 구현해야 한다.</p>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>gigagenie.voice.onRequestClose=function(){
    // 3rd party 내부 웹 서비스 종료 처리…
    ….
    gigagenie.voice.svcFinished(null,function(result_cd,result_msg,extra){
    };
});
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine">(GiGA Genie 구구단)</a>에서 확인 가능합니다</p>