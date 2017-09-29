# 데이터 설정 API

<h2> gigagenie.appdata.setKeyData </h2>

<p>특정 이름의 데이터네임스페이스에 Key 의 Data 를 설정한다.</p>
<ul>
<li>
<p>function setKeyData(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 설정하고자 하는 key 의 appdata Namespace</li>
<li>options.key : String, Mandatory 로 해당 NameSpace 에서 설정하고자 하는 데이터의 Key</li>
<li>options.data : String, Mandatory 로 해당 NameSpace 의 Key 에 설정된 데이터</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다</p>
<ul>
<li>200: 성공</li>
<li>403: 해당 NameSpace 가 존재하지 않음</li>
<li>406: 저장 Key 개수 초과</li>
<li>413: 데이터 용량 초과</li>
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
options.data='helloappdata';
gigagenie.appdata.setKeyData(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(options.key + &quot;:&quot; + extra.data + &quot; is set&quot;);
    } else {
        console.log(&quot;Error&quot;);
    }
});
//promise 방식
var options={};
options.namespace='userappprofile';
options.key='appusername';
options.data='helloappdata';
gigagenie.appdata.setKeyData (options).then(function(extra){
    console.log(options.key + &quot;:&quot; + extra.data + &quot; is set&quot;);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;Error&quot;);
})
</code></pre>
<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-2048">(GGiGA Genie 2048)</a>에서 확인 가능합니다</p>