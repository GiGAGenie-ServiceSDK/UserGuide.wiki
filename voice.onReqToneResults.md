# 화자식별 목소리 등록 이벤트 수신 API

## ~~gigagenie.voice.onReqToneResults~~ _(Deprecated)_

<p>화자인식(식별/인증) 목소리 등록 요청 Push 를 보내고 해당 결과를 수신하는 콜백이다.</p>
<ul>
<li>
<p>gigagenie.voice.onRegToneResults 콜백 구현</p>
</li>
<li>
콜백은 function callback(extra) 로 구현해야 하며 extra는 다음의 값이 전달된다.<ul>
<li>
<p>extra.regResult: String, Mandatory 로 등록 이벤트이며 다음의 값을 가진다.</p>
<ul>
<li>extra.regEvent=”01”: (화자식별) 목소리 등록 모드</li>
<li>extra.regEvent=”03”: (화자식별) 목소리 종료 모드</li>
<li>extra.regEvent=”04”: (화자식별) 목소리 취소 모드</li>
<li>extra.regEvent=”11”: (화자인증) 목소리 등록 모드</li>
<li>extra.regEvent=”13”: (화자인증) 목소리 종료 모드</li>
<li>extra.regEvent=”14”: (화자인증) 목소리 취소 모드</li>
</ul>
</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.voice.onReqToneResult=function(extra){
    if(extra.reqEvent===”01”){
    } else if ( ......
       ......
    }
});
</code></pre>
