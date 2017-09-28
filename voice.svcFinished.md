# 서비스종료 API

<h2> gigagenie.voice.svcFinished </h2>

<p>음성명령(닫기)이나 리모컨 나가기 키에 의한 서비스 종료 요청을 수신하거나
화면상의 ‘닫기’ 버튼 클릭 시 자체 종료처리(e.g. 앱 세션 정리)를 진행하고 종료
처리한다. 종료 요청을 수신하고 자체 종료 처리 후 서비스종료 API 를 명시적으로
호출해 주어야 해당 서비스가 종료된다.</p>
<ul>
<li>
<p>function svcFinished(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>extra 값은 null 이다.</p>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.voice.svcFinished(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;service finish success&quot;);
    };
});
//promise 방식
gigagenie.voice.svcFinished(options).then(function(extra){
    console.log(&quot;service finish success&quot;);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;service finish fail&quot;);
})
</code></pre>
