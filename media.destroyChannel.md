# Channel 제거

<h2>gigagenie.media.destroyChannel</h2>

<p>createChannel로 생성한 Channel을 제거한다. </p>
<ul>
<li>
<p>function destroyChannel(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.channeltype: webrtcaudio </li>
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
options.sessionid=’12345;
gigagenie.media.destroyRelayChannel(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(‘createRelayChannel Success..’);
    } else {
        console.log("createRelayChannel Fail”);
    }
});
~~~