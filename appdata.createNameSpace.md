# 데이터네임스페이스생성 API 

<h2> gigagenie.appdata.createNameSpace </h2>

<p>특정 이름의 데이터네임스페이스를 생성한다.</p>
<ul>
<li>
<p>function createNameSpace(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.namespace : String, Mandatory 로 생성하고자 하는 NameSpace 이름이다.</li>
<li>options.shareflag : String, Mandatory 로 해당 NameSpace 에 대한 공유여부를 설정한다. (이용가이드 V1.0 에서는 options.shareflag 는 ‘N’ 만 지원)<ul>
<li>options.shareflag = ‘N’ : App 전용 데이터 생성</li>
</ul>
</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>409: 이미 존재하는 namespace 임</li>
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
options.shareflag=’N’;
gigagenie.appdata.createNameSpace(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Namespace creation is success.&quot;);
    } else {
        console.log(&quot;Namespace creation is fail.&quot;);
    }
});

//promise 방식
var options={};
options.namespace=’userappprofile’;
options.shareflag=’N’;
gigagenie.appdata.createNameSpace (options).then(function(extra){
    console.log(&quot;Namespace creation is success.&quot;);
}).catch(function(result_cd,result_msg,extra){
    console.log(&quot;Namespace creation is fail.&quot;);
})
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-2048">(GGiGA Genie 2048)</a>에서 확인 가능합니다</p>