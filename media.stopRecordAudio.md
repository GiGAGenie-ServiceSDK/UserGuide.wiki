# 음성 녹음 중지 API

<h2>gigagenie.media.stopRecordAudio</h2>

음성 녹음을 중지한다. 음성 녹음 중지 API는 즉시 응답하며, [media.onVoiceRecordComplete][4.6.5] 에 503으로 오류 이벤트가 전달된다. 

<ul>
<li>
<p>function stopRecordAudio(options,callback)</p>
</li>
<li>
<p>options는 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>404: 음성녹음 요청 중이 아님</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>사용 예 </p>
<pre><code>
gigagenie.media.onVoiceRecordComplete=function(result_cd,inBuffer){
	if(result_cd===200) {
		console.log('recording success');
	} else if(result_cd===503){
console.log('recording interruppted’);
} else console.log('recording fail:'+result_cd)
};
gigagenie.media.stopRecordAudio(null,function(result_cd,result_msg,extra){
console.log(result_cd);
});

</code><pre>

[4.6.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onVoiceRecordComplete 
