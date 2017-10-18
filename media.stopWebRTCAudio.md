# WebRTC Audio 연결 해제

<h2>gigagenie.media.stopWebRTCAudio</h2>

<p>

`createChannel` 에서 생성하고 `startWebRTCAudio`에서 시작한 webrtcaudio 연결을 멈춘다. </p>
<ul>
<li>
<p>function stopWebRTCAudio(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.sessionid : createChannel에서 생성한 sessionid이다.</li>
</ul>

<li>result_cd 는 다음과 같이 정의된다.
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>

<li>
<p>extra값은 null이다.</p>
</li>

<li>
<p>사용 예</p>
</li>
</ul>

~~~
//callback 방식
var options={};
options.sessionid=’123456;
gigagenie.media.stopWebRTCAudio(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(‘stopWebRTCAudio Success..’);
    } else {
        console.log("stopWebRTCAudio Fail”);
    }
});
~~~