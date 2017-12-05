# 음성선택번호수신 API

<h2> gigagenie.voice.onSelectedIndex</h2>

[voice.setKwsVoiceRecv][4.2.4] 의 음성 선택번호 수신 설정 API 호출에 따라 사용자가 KWS 이후 발화한 번호 정보를 전달한다. 번호는 1-6번까지만 인식 가능하다.</p>
<ul>
<li>
<p>gigagenie.voice.onSelectedIndex 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(event) 로 구현해야 하며 event 는 선택된 숫자가 넘겨진다.</p>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>gigagenie.voice.onSelectedIndex=function(event){
    switch(event){
        case 1:
            //1번 선택
            break;
        case 2:
            //2번 선택
            break;
        case 3:
            //3번 선택;
        case 4:
            //4번 선택
            break;
        default:
            break;
});
</code></pre>

[4.2.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setKwsVoiceRecv