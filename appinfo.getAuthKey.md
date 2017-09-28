# AuthKey 조회 API

<h2>gigagenie.appinfo.getAuthKey</h2>

<p>해당 앱에 대한 G-Box 의 AuthKey 를 조회한다.</p>
<ul>
<li>
<p>function getAuthKey(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>404: AuthKey 설정되어 있지 않음</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>result_cd 가 200 이면 extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.authkey: String, Mandatory 로 authKey 값이다.</li>
<li>extra.settime: String, Mandatory 로 authKey 가 설정된 시간이다. (형식: YYYYMMDDhhmmss, 20170519184202)</li>
<li>extra.duetime: String, Mandatory 로 authKey 의 만료 예정 시간이다.</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
gigagenie.appinfo.getAuthKey(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Key value is &quot; + extra.authkey);
        console.log(&quot;SetTime value is &quot; + extra.settime);
        console.log(&quot;DueTime value is &quot; + extra.duetime);
    } else if(result_cd===404){
        console.log(&quot;Key is not set.&quot;);
    } else {
        console.log(&quot;getAuthKey is fail.&quot;);
    }
});
//promise 방식
var options={};
gigagenie.appinfo.getAuthKey(options).then(function(extra){
        console.log(&quot;Key value is &quot; + extra.authkey);
        console.log(&quot;SetTime value is &quot; + extra.settime);
        console.log(&quot;DueTime value is &quot; + extra.duetime);
}).catch(function(result_cd,result_msg,extra){
    if(result_cd===404){
        console.log(&quot;Key is not set.&quot;);
    } else {
        console.log(&quot;getAuthKey is fail.&quot;);
    }
})
</code></pre>
