# 음성명령 수신설정 API

<h2> gigagenie.voice.setKwsVoiceRecv </h2>

음성명령은 기본적으로는 번호 선택은 OTV 채널 선택, 확인/취소 등은 기본 메시지가 전달된다. 이를 setKwsVoiceRecv로 3rd Party Web 에서 전달받을 수 있다. <br>
<b>(음성 선택 번호 수신)</b> 번호로 선택 가능한 UI에서 사용자가 KWS 이후 발화한 번호를 3rd Party App 에 전달하도록 설정한다.(디폴트는 OTV 채널 실행) 앱을 다시 실행하거나, 다른 웹페이지로 이동하면 디폴트로 변경된다. [voice.getVoiceText][4.2.1] 음성인식API의 mode 2번의 경우 3rd Party App에서 직접 요청을 하는 상황에서 사용되며 voice.setKwsVoiceRecv 는 KWS 이후 발화 해석에서 번호 선택시 [voice.onSelectedIndex][4.2.5] 로 전달한다. <br>
<b>(음성 확인/취소 수신)</b> KWS 이후 발화한 내용이 확인/취소에 해당할 경우 해당 내용을 3rd Party App 에 전달하도록 설정한다. 앱을 다시 실행하거나, 다른 웹페이지로 이동하면 디폴트로 변경된다. [voice.getVoiceText][4.2.1] 음성인식 API의 mode2 번의 경우 3rd Party App에서 직접 요청하는 상황에서 사용되며 voice.setKwsVoiceRecv 는 KWS 이후 발화 해석에서 확인/취소로 수신시 [voice.onVoiceCommand][4.2.3] 로 전달한다. 확인 및 취소 발화는 [voice.getVoiceText][4.2.1] 의 내용과 동일하다.

<ul>
<li>
<p>function setKwsVoiceRecv(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.flag : number, mandatory 로 다음의 값을 가진다.</li>
<ul>
<li>options.flag=0 : OTV 채널 실행으로 변경</li>
<li>options.flag=1 : ContainerApp 에서 음성선택번호 및 확인/취소 수신</li>
</ul>
</ul>
</li>
<li>
<p>result_cd에 다음의 값이 전달된다.</p>
<ul>
<li>200 : 성공</li>
<li>500: 시스템 에러</li>
</ul>
</li>
<li>Extra는 null이다.</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>var options={};
options.flag=1;
gigagenie.voice.setKwsVoiceRecv (options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log("setKwsVoiceRecv success”);
    };
});
</code></pre>

[4.2.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.getVoiceText
[4.2.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onSelectedIndex
[4.2.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVoiceCommand