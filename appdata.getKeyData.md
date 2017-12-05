# 데이터 조회 API 

<h2> gigagenie.appdata.getKeyData </h2>

<p>특정 이름의 데이터네임스페이스의 Key 에 대한 Data 를 조회한다.</p>
<ul>
<li>
<p>function getKeyData(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 조회하고자 하는 appdata Namespace</li>
<li>options.key : String, Mandatory 로 해당 NameSpace 에서 조회하고자 하는 데이터 Key</li>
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
<li>extra 값에 다음이 설정되어 전달된다.
<ul>
<li>extra.data : String, Mandatory 로 key에 대한 text 데이터가 전달된다.</li>
</ul></li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.namespace=’userappprofile’;
options.key=’appusername’;
gigagenie.appdata.getKeyData(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(options.key + &quot;:&quot; + extra.data);
    } else {
        console.log(&quot;Error&quot;);
    }
});
//promise 방식
var options={};
options.namespace=’userappprofile’;
options.key=’appusername’;
gigagenie.appdata.getKeyData (options).then(function(extra){
    console.log(options.key + &quot;:&quot; + extra.data);
}).catch(function(result_cd,result_msg,extra){
console.log(&quot;Error&quot;);
})
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-2048">(GGiGA Genie 2048)</a>에서 확인 가능합니다</p>