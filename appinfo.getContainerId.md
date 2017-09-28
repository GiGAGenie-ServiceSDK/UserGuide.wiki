# ContainerId 조회 API

<h2>gigagenie.appinfo.getContainerId</h2>

<p>해당 앱에 대한 G-Box 의 ContainerId 를 조회한다.</p>
<ul>
<li>
<p>function getContainerId(options,callback)</p>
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
<p>extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.containerid: String, Mandatory 로 Container 의 ID 값이다.</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
gigagenie.appinfo.getContainerId(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;The container id is &quot; + extra.containerid);
    } else {
        console.log(&quot;getContainerId is fail.&quot;);
    }
});
//promise 방식
var options={};
gigagenie.appinfo.getContainerId(options).then(function(extra){
    console.log(&quot;The container id is &quot; + extra.containerid);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;getContainerId is fail.&quot;);
})
</code></pre>
