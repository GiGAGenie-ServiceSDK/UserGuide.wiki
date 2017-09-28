# AuthKey 삭제 API

<h2>gigagenie.appinfo.delAuthKey </h2>

<p>해당 앱에 대한 G-Box 의 AuthKey 를 삭제한다.</p>
<ul>
<li>
<p>function delAuthKey(options,callback)</p>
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
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
gigagenie.appinfo.delAuthKey(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;AuthKey Deleting is Success&quot;);
    } else {
        console.log(&quot;AuthKey Deleting is fail.&quot;);
    }
});
//promise 방식
var options={};
gigagenie.appinfo.setAuthKey(options).then(function(extra){
        console.log(&quot;AuthKey Deleting is Success&quot;);
}).catch(function(result_cd,result_msg,extra){
        console.log(&quot;AuthKey Deleting is fail.&quot;);
})
</code></pre>
