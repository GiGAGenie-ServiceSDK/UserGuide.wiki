# 음성 필터 삭제 API

<h2> gigagenie.voice.resetVoiceFilter </h2>

<p>음성필터 설정를 초기화 한다. 권한을 가진 appid만 호출 가능하다.</p>
<ul>
<li>
<p>gigagenie.voice.resetVoiceFilter</p>
</li>
<li>
<p>options는 null이다.</p>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
gigagenie.voice.resetVoiceFilter(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log("Reset Keyword");
    };
});
//promise 방식
var options={};
gigagenie.voice.resetVoiceFilter(options).then(function(extra){
    console.log("Reset Keyword");
}).catch(function(result_cd,result_msg,extra){

})
</code></pre>
