# 통화요청 API 

<h2> gigagenie.call.requestCall </h2>

<p>입력한 번호로 GiGA Genie 통화 서비스를 요청한다.</p>
<ul>
<li>
<p>function requestCall(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.callnumber : String, Mandatory 로 callNumber 에 통화를 요청한다.</li>
<li>options.calltype : Int, Mandatory 로 0 은 음성통화, 1 은 영상통화를 요청한다.</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.callnumber=&quot;021234567&quot;;
options.calltype=0;
gigagenie.call.requestCall(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Received Call Number is &quot;+extra.callnumber);
    };
});

//promise 방식
var options={};
options.callnumber=&quot;021234567&quot;;
options.calltype=0;
gigagenie.call.requestCall(options).then(function(extra){
    console.log(&quot;Received Call Number is &quot;+extra.callnumber);
}).catch(function(result_cd,result_msg,extra){
//
})
</code></pre>
