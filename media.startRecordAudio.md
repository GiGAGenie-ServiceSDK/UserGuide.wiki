# 음성 녹음 API

<h2>gigagenie.media.startRecordAudio</h2>

음성 녹음 및 녹음 데이터를 전달한다. 음성 녹음 API 호출시 즉시 결과값이 리턴되며 녹음이 완료되면 onVoiceRecordComplete Event( [media.stopRecordAudio][4.6.6]  참고) 가 발생하면서 데이터가 전달(JavaScript의 AudioBuffer 또는 HTTP Post )된다.

<ul>
<li>
<p>function startRecordAudio(options,callback)</p>
</li>
<li>
<p>options는 다음과 같다.</p>
<ul>
<li>options.delivery : String, Mandatory 로 녹음파일 전달 방법이다. 다음의 두가지 방법이 지원된다.
<ul>
<li>options.delivery=’memory’ : 녹음 데이터를 JavaScript 의 audioBuffer 로 전달한다.</li>
<li>options.delivery=’webhook’ : 녹음 데이터를 HTTP Post 로 전달한다. 이 경우 다음의 options을 설정해야 한다.</li>
<ul><li>options.url : 녹음 데이터를 전달 받기 위한 http post url</li></ul>
</ul>
</li>
<li>options.recordTime: Number, Mandatory 로 녹음할 시간(초단위)이다. 음성 녹음은 최대 5분까지 가능하다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>400: 요청 파라미터가 없거나, 5분 이상의 녹음 요청에 대한 오류</li>
<li>405: 잘못된 delivery 옵션</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예 </p>
<ul><li>

사용 예는 음성 녹음 수신 API ( [media.onVoiceRecordComplete ][4.6.5] )와 같이 설명한다.</li></ul>
</li>
</ul>

[4.6.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.stopRecordAudio
[4.6.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onVoiceRecordComplete 
