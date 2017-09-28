# 소프트 키보드 표시

<h2>gigagenie.media.showSoftKeyboard</h2>

<p>화면에 소프트키보드를 표시한다.</p>
<ul>
<li>
<p>function showSoftKeyboard(options,callback)</p>
</li>
<li>
<p>options은 다음과 같다.</p>
<ul>
<li>options.showFlag : Boolean, Softkeyboard 표시 여부</li>
</ul>
</li>
<li>
result_cd 는 다음과 같이 정의된다.
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
extra값은 200일 경우 다음이 전달된다.
<ul>
<li>extra.authResult: String 으로 인증 결과가 전달된다.</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
options.showFlag=true;
gigagenie.media.showSoftKeyboard(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(‘showSoftKeyboard Success..’);
    } else {
        console.log("showSoftKeyboard Fail”);
    }
});
</code></pre>