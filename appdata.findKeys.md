# Key 찾기 API

<h2> gigagenie.appdata.findKeys </h2>

<p>특정 이름의 데이터네임스페이스에서 Key 를 찾는다.</p>
<ul>
<li>
<p>function findKeys(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 조회하는 key 의 appdata Namespace</li>
<li>options.keytext : String, Mandatory 로 해당 NameSpace 에서 조회하고자 하는 KeyText</li>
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
<p>extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.keys : String Array, Mandatory 로 해당 keytext 로 찾은 Key 배열이 전달된다. </li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.namespace='userappprofile';
options.keytext='appuser';
gigagenie.appdata.findKeys(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Find Key Count=&quot; + extra.keys.length);
        extra.keys.forEach(function(key){
            console.log(&quot;Key is &quot;+ key);
        });
    } else {
        console.log(&quot;Error&quot;);
    }
});
//promise 방식
var options={};
options.namespace='userappprofile';
options.keytext='appuser';
gigagenie.appdata.findKeys (options).then(function(extra){
    console.log(&quot;Find Key Count=&quot; + extra.keys.length);
    extra.keys.forEach(function(key){
        console.log(&quot;Key is &quot;+ key);
    });
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;Error&quot;);
})
</code></pre>
