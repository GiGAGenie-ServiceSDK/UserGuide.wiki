# WebRTC Audio 연결

<h2>gigagenie.media.startWebRTCAudio</h2>

[media.createChannel][4.6.7] 에서 생성한 channel에(channeltype=’webrtcaudio’) WebRTC 프로토콜 기반 Audio Stream 을 연결한다. 현재는 단방향으로만 지원한다. 

<ul>
<li>
<p>function startWebRTCAudio(options,callback)</p>
</li>
<li>
<p>options은 다음과 같다.</p>
<ul>
<li>

options.sessionid : String, Mandatory로 [media.createChannel][4.6.7] 에서 생성한 webrtcaudio Channel의 sessionid이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li><p>extra값은 null이다.</p></li>
<li>
<p>사용 예 </p>
<pre><code>
//callback 방식
var options={};
options.sessionid=’123456;
gigagenie.media.startWebRTCAudio(options,function(result_cd,result_msg,extra){
if(result_cd===200){
console.log(‘startWebRTCAudio Success..’);
    } else {
console.log("startWebRTCAudio Fail”);
    }
});

</code><pre>

[4.6.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel 