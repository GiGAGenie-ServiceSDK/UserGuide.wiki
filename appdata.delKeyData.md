# 데이터 삭제 API

<h2> gigagenie.appdata.delKeyData </h2>

<p>특정 이름의 데이터네임스페이스에 Key 와 Data 를 삭제한다.</p>
<ul>
<li>
<p>function delKeyData(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 삭제하고자 하는 key 의 appdata Namespace</li>
<li>options.key : String, Mandatory 로 해당 NameSpace 에서 삭제하고자 하는 Key</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>403: 해당 NameSpace 가 존재하지 않음</li>
<li>404: 해당 Key 가 존재하지 않음</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.namespace='userappprofile';
options.key='appusername';
gigagenie.appdata.delKeyData(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(options.key + &quot;:&quot; + extra.data + &quot; is deleted&quot;);
    } else {
        console.log(&quot;Error&quot;);
    }
});
//promise 방식
var options={};
options.namespace='userappprofile';
options.key='appusername';
gigagenie.appdata.delKeyData (options).then(function(extra){
    console.log(options.key + &quot;:&quot; + extra.data + &quot; is deleted&quot;);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;Error&quot;);
})
</code></pre>
