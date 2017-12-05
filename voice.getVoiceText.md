# 음성 인식 API

<h2> gigagenie.voice.getVoiceText </h2>

<p>사용자에게 음성 안내 후 음성 인식을 한다. TTS 출력 중에 stopTTS를 수신하면
TTS와 음성인식 모두 종료된다. 음성인식이 진행되면 해당 음성인식을 종료할 수 없다. (Timeout으로 처리)</p>
<ul>
<li>
<p>function getVoiceText(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.mode : Int, Mandatory 로 음성 인식 결과의 후처리를 설정한다.
<ul>
<li>options.mode=0 : 음성인식 결과를 전달한다.
<li>options.mode=1 : 음성인식 결과를 대화서버로 전달한다.<br>음성인식결과는 undefined 로 전달되며, 이후, onActionEvent 로 이벤트를 받거나, 다른 앱이 실행된다.</li>
<li>options.mode=2 : 확인에 대한 음성인식을 수행한다. <br>음성인식결과는 undefined 로 넘겨지며 이후 onVoiceCommand 로 확인에 대한 인식 결과인 “confirm”, “cancel”을 전달한다. 확인으로 해석되지 않는 경우 결과값이 전달되지 않는다. 확인 취소는 다음의 발화에 의해 해석된다.</li>
<ul>
<li>확인 : “확인”, “그래”, “응” 으로 발화한 경우이다.</li>
<li>취소: “취소”, “아니”, “아니요”로 발화한 경우이다. <br>번호 선택에 대한 음성인식결과는 undefined으로 넘겨지며 이후 onSelectedNumber에 인식된 번호를 전달된다. 번호가 인식되지 않으면 결과값이 전달되지 않는다. 번호는 1-6번까지만 전달된다.</li>
</ul>
</ul>
<li>options.voicemsg : String, Optional으로 voicemsg 내용을 TTS로 재생한 후 음성 인식을 시작한다.</li>
<li>options.ttslanguage : Number, Optional으로 voicemsg를 TTS로 재생할 언어를 설정한다. 이 값이 설정되어 있지 않으면 기본으로 한국어를 설정한다.
<ul><li>options.ttslanguage=0 : 한국어 설정(default)</li>
<li>options.ttslanguage=1 : 영어</li>
<li>options.ttslanguage=2 : 중국어</li>
<li>options.ttslanguage=3 : 일본어</li>
</ul></li>
<li>options.voicelanguage : Number, Optional으로 음성인식에서 사용할 언어를 설정한다. 이 값이 설정되어 있지 않으면 기본으로 한국어를 설정한다.
<ul>
<li>options.voicelanguage=0 : 한국어 설정(default)</li>
<li>options.voicelanguage=1 : 영어</li>
<li>options.voicelanguage=2 : 중국어</li>
<li>options.voicelanguage=3 : 일본어</li>
</ul></li>
<li>options.timeout: Number, Optional로 음성인식 대기 시간(초)을 설정한다. 10초 이하로만 설정 가능하며, 이 값이 없으면 10초가 기본 대기 시간이다.</li>
<li>options.text: String, Optional 로 음성인식의 정확도를 계산하기 위하여 인식되어야 하는 Text 이다. 정확도는 voicelanguage가 1(영어)인 경우에 대해서만 지원된다.</li>
</ul>
</ul>
<ul>
<li>
<p>result_cd 에 다음의 값이 전달된다.</p>
<ul>
<li>200: 음성인식 성공, extra.voicetext에 인식된 결과가 전달된다.</li>
<li>500: Timeout 발생 등으로 음성 인식 실패, extra.voicetext에는 “ASR session timeout” 가 전달된다</li>
<li>501: KWS(KeyWord Spotting)에 의해 정지됨</li>
<li>502: 재생 실패</li>
<li>503: stopTTS에 의한 TTS 종료</li>
<li>504: mute 상태로 TTS 재생 불가</li>
<li>505: 처리 용량 초과(다국어 음성인식 중 서버 용량 초과시 발생)</li>
</ul>
<li>
<p>extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.voicetext : String, Mandatory 로 음성인식된 Text 가 전달된다.</li>
<li>extra.accuracy : Number, Optional로 인식된 결과의 정확도이다. (options.text가 설정되어 있고 options.voicelanguage가 1인 경우에만 설정되어 리턴됨) </li>
</ul>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식으로, 즉시 음성 인식을 할 경우
gigagenie.voice.getVoiceText(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Received Text is &quot;+extra.voicetext);
    };
});
//callback 방식으로, TTS로 재생한 후 음성 인식을 할 경우
var options={};
options.voicemsg=&quot;생년월일을 말해 주세요&quot;
gigagenie.voice.getVoiceText(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Received Text is &quot;+extra.voicetext);
    };
});
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine">(GiGA Genie 구구단)</a>에서 확인 가능합니다</p>