# AuthKey 설정 API

<h2> gigagenie.appinfo.setAuthKey </h2>

<p>해당 앱에 대한 G-Box 의 AuthKey 를 설정한다.</p>
<ul>
<li>
<p>function setAuthKey(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같다.</p>
<ul>
<li>options.authkey : String, Mandatory 로 설정하고자 하는 authkey 이다. (자리수 제한 있음:256Byte, 2048Bit)</li>
<li>options.duetime : String, Optional 로 설정하고자 하는 authkey 의 만료 시간이다. (형식: YYYYMMDDhhmmss, 20170519184202)</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>400: authkey 제한 초과</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.authkey=’asdasldkjalskdasd’;
options.duetime=’20180519184202’;
gigagenie.appinfo.setAuthKey(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;AuthKey Set is Success&quot;);
    } else {
        console.log(&quot;AuthKey Set is fail.&quot;);
    }
});
//promise 방식
var options={};
options.authkey=’asdasldkjalskdasd’;
options.duetime=’20180519184202’;
gigagenie.appinfo.setAuthKey(options).then(function(extra){
        console.log(&quot;AuthKey Set is Success&quot;);
}).catch(function(result_cd,result_msg,extra){
    if(result_cd===400){
        console.log(&quot;AuthKey Size exceeded.&quot;);
    } else {
        console.log(&quot;AuthKey Set is fail.&quot;);
    }
})
</code></pre>
