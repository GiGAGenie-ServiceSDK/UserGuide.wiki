# Screen 제한 조회 API

<h2>gigagenie.appinfo.getScreenLimit </h2>

<p>Screen 이용 제한 상태를 조회한다.</p>
<ul>
<li>
<p>function getScreenLimit(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>extra에는 다음의 값이 전달된다.</p>
<ul>
<li>limit : true이면 Screen 이용 불가 상태(대기모드에서 호출)</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
gigagenie.appinfo.getScreenLimit(options,function(result_cd,result_msg,extra){
    if(result_cd===200 && extra.limit==true){
        console.log(&quot;Display is avaliable&quot;);
    } else {
        console.log(&quot;getDisplayAvailable is fail.&quot;);
    }
});
</code></pre>