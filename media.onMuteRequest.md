# Mute 이벤트 API 

<h2>gigagenie.media.onMuteRequest</h2>

<p>G-Box 의 복합 상황에서 ContainerApp에 Mute 요청 이벤트 수신하는 콜백이다. G-Box 복합 상황은 ContainerApp 에서 준수해야 되는 사항으로 HTML에서 동영상, 오디오 플레이시에 onMuteRequest 이벤트를 수신하여 동영상, 오디오의 음성을 Off 해야 한다. (강제 사항으로, App 차단 가능함)</p>
<ul>
<li>
<p>gigagenie.media.onMuteRequest</p>
</li>
<li>
<p>콜백은 function callback(extra)로 구현해야 하며 extra에는 mute값이 전달된다.</p>
<ul>
<li>mute: 오디오 On/Off에 대한 Boolean 값으로, true인 경우 오디오를 Off 시켜야 하며, false인 경우 mute가 해제된 경우 수신된다.</li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
gigagenie.media.onMuteRequest=function(extra){
    if(extra.mute){
        console.log(&quot;mute requested &quot;);
	//동영상, 오디오 Mute
    } else {
	console.log(&quot;mute is released &quot;);
	//동영상, 오디오 Mute 해제
    };
});
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine">(GiGA Genie 구구단)</a>에서 확인 가능합니다</p>