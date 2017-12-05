# 리모컨 키 이벤트 수신 API 

<h2>gigagenie.media.onRemoteKeyEvent</h2>

JS Keycode가 없는 리모컨 키 이벤트를 수신한다. (JS Keycode는 [리모컨 Key Code 가이드][리모컨 Key Code 가이드] 참고)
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
    console.log("Getting onRemoteKeyEvent.”+extra.key);
});
</code></pre>

[리모컨 Key Code 가이드]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%B0%B8%EA%B3%A0%EC%82%AC%ED%95%AD#%EB%A6%AC%EB%AA%A8%EC%BB%A8-key-code-%EA%B0%80%EC%9D%B4%EB%93%9C