# TTS API

<h2> gigagenie.voice.sendTTS</h2>

<p>입력 Text 를 사용자에게 음성으로 전달한다. stopTTS API에 의해서 중지된다.</p>
<ul>
<li>
<p>function sendTTS(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.ttstext : String, Mandatory 로 ttstext 를 입력 Text 로 TTS 를 실행한다. ttstext 에 다음의 TAG 를 붙일 수 있다.
<ul>
<li>[DS] ~ [/DS] : TAG 사이의 숫자를 끊어 읽는다. 숫자는 기본적으로 붙여서 읽도록 되어 있다.
<ul>
<li>예: [DS]1234[/DS]는 "일이삼사"로, 1234는 "천이백삼십사"로 플레이한다.</li>
</ul>
<li>[IS] ~ [/IS] : TAG 사이의 알파벳, 숫자 등을 끊어 읽는다.
<ul>
<li>예: [IS]name[/IS] 는 '엔에이엠이'로 name은 "네임"으로 플레이한다.</li>
</ul>
<li>[P1] : 100ms의 묵음을 삽입한다.</li>
<li>[P2] : 200ms의 묵음을 삽입한다.</li>
<li>[P3] : 300ms의 묵음을 삽입한다.</li>
<li>[P4] : 500ms의 묵음을 삽입한다.</li>
<li>[P5] : 1000ms(1초)의 묵음을 삽입한다.</li>
<li>[P6] : 2000ms(2초)의 묵음을 삽입한다.</li>
<li>[LANG-EN]English[/LANG-EN] : 영어 발음으로 TTS를 출력한다.
(예: "사과는 영어로 [LANG-EN]apple[/LANG-EN] 입니다")</li>
<li>[LANG-CN]中文[/LANG-CN] : 중국어 발음으로 TTS를 출력한다.</li>
<li>[LANG-JP]日本語[/LANG-JP] : 일본어 발음으로 TTS를 출력한다.</li>
</ul>
<li>options.language : Number, Optional 으로, 재생할 언어를 설정한다. 이 값이 설정되어 있지 않으면 기본으로 한국어를 설정한다.
<ul>
<li>options.language=0 : 한국어 설정(default)</li>
<li>options.language=1 : 영어</li>
<li>options.language=2 : 중국어</li>
<li>options.language=3 : 일본어</li>
</ul></li>
</ul>
</li>
<li>
<p>extra 값은 null 이다.</p>
</li>
<ul>
<li>
<p>result_cd 에 다음의 값이 전달된다.</p>
<ul>
<li>200: TTS 재생 성공</li>
<li>409: sendTTS로 TTS 재생중임</li>
<li>501: KWS(KeyWord Spotting)에 의해 정지됨</li>
<li>502: 재생 실패</li>
<li>503: 다른 App에서 TTS 중지 메시지를 보냄(stopTTS에 의한 종료)</li>
<li>504: mute 상태로 TTS 재생 불가</li>
</ul>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.ttstext=”안녕기가지니[P2]일반숫자[P2]1234[P2]끊어읽기[DS]1234[/DS]”;
gigagenie.voice.sendTTS(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        //do next action
    } else {
        //extra.reason 에 voice 오류 전달.
    };
});
</code></pre>