# 음성 녹음 중지 API 

<h2>gigagenie.media.stopRecordAudio</h2>

<p>음성 녹음을 중지한다. 음성 녹음 중지 API는 즉시 응답하며, onVoiceRecordComplete 에 503으로 오류 이벤트가 전달된다. </p>
<ul>
<li>
<p>function stopRecordAudio(options,callback)</p>
</li>
<li>
options 은 null 이다.
<ul>
<li>result_cd 는 다음과 같이 정의된다.</li>
<ul><li>200: 성공</li></ul>
<ul><li>404: 음성녹음 요청중이 아님</li></ul>
<ul><li>500: 시스템 Error</li></ul>
</ul>
</li>

<li>
사용 예
</li>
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
</code></pre>
</ul>
