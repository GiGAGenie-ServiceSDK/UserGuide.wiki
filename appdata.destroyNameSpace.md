# 데이터네임스페이스삭제 API

<h2> gigagenie.appdata.destroyNameSpace </h2>

<p>특정 이름의 데이터네임스페이스를 생성한다. 네임스페이스 삭제시, 해당 네임스페이스의 모든 데이터도 삭제된다.</p>
<ul>
<li>
<p>function destroyNameSpace(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 로 삭제하고자 하는 NameSpace 이름이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>404: 존재하지 않는 네임스페이스임</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.namespace=’userappprofile’;
gigagenie.appdata.destroyNameSpace(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Namespace destroy is success.&quot;);
    } else {
        console.log(&quot;Error&quot;);
    }
});
//promise 방식
var options={};
options.namespace=’userappprofile’;
gigagenie.appdata.destroyNameSpace (options).then(function(extra){
    console.log(&quot;Namespace destroy is success.&quot;);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;Namespace creation is fail.&quot;);
})
</code></pre>