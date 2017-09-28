# 리모컨 키 이벤트 수신 API 

<h2>gigagenie.media.onRemoteKeyEvent</h2>

<p>JS Keycode가 없는 리모컨 키 이벤트를 수신한다. (JS Keycode는 5.2 참고)</p>
<ul>
<li>
<p>gigagenie.media.onRemoteKeyEvent</p>
</li>
<li>
<p>콜백은 function callback(extra)로 구현해야 하며 extra에는key 값이 전달된다.</p>
<ul>
<li>
extra.key : 키 코드 값
<ul>
<li>◀ : “prev”</li>
<li>▶ : “next”</li>
<li>*  : “asterisk”</li>
<li># : “sharp”</li>
</ul>
</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>
<pre><code>//callback 방식
gigagenie.media.onRemoteKeyEvent=function(extra){
    console.log("Getting onRemoteKeyEvent.”+extra..key);
});
</code></pre>