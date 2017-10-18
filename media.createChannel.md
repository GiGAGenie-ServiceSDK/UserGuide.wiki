# Channel 생성 

<h2>gigagenie.media.createChannel</h2>

<p>기가지니와 P2P로 데이터를 전송하기 위한 Channel을 생성한다. 이 API는 WebRTC로 Audio/Video 스트림을 연결하기 위한 Signal Channel 에 활용된다. </p>
<ul>
<li>
<p>function createChannel(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.channeltype : String Mandatory로 생성하고자 하는 Channel 유형이다. 다음의 유형을 지원한다.
<ul>
<li>channeltype=’webrtcaudio : WebRTC Audio Stream Signal Channel 생성(참고 사항 5.4, 6. 별첨 참고)</li>
<li>options.usecontainerid : boolean 값으로 channelID로 ContainerID를 이용한다.</li>
</ul>
</ul>

<ul>
<li>result_cd 는 다음과 같이 정의된다.
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</ul>

<li>
<p>extra값은 200일 경우 다음이 전달된다.</p>
<ul>
<li>extra.sessionid: String으로 Channel 서버에서 채널 참여를 위한 id이다. (options.useContainerId 가 true일 경우 containerid를 반환)</li>
</ul>
</li>

<li>
<p>사용 예</p>
</li>
</ul>

~~~
//callback 방식
var options={};
options.channeltype=’audio’;
options.usecontainerid=true;
gigagenie.media.createRelayChannel(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(‘createRelayChannel Success..’);
    } else {
        console.log("createRelayChannel Fail”);
    }
});
~~~