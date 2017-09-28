# 음성명령수신 API

<h2> gigagenie.voice.onVoiceCommand</h2>

<p>다음페이지, 이전페이지등 음성 명령 코드를 수신한다.</p>
<ul>
<li>
<p>gigagenie.voice.onVoiceCommand 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(event,extra) 로 구현해야 하며 event 는 다음의 음성명령에 대해서 Text 로 전달한다. 확인, 취소는 4.2.1 의 getVoiceText 의 mode=2에 대한 응답을 전달한다.</p>
<ul>
<li>다음페이지: nextPage</li>
<li>이전페이지: prevPage</li>
<li>다음으로: naviNext</li>
<li>이전으로: naviPrev</li>
<li>확인:confirm</li>
<li>취소:cancel</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>gigagenie.voice.onVoiceCommand=function(event){
    switch(event){
        case 'nextPage':
            //navigate next page
            break;
        case 'prevPage':
            //navigate prev page
            break;
        default:
            break;
    }
};
</code></pre>
