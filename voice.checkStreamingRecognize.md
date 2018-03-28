# 스트리밍음성인식 모드 조회

<h2>gigagenie.voice.checkStreamingRecognize</h2>

스트리밍 음성인식모드 상태를 확인한다. 

* Function checkStreamingRecognize(options,callback)  
* options 은 null 이다.  
* result_cd에 다음의 값이 전달된다.  
  * 200 : 모드 조회 성공
  * 500 : 시스템 오류
  * 503 : 현재 Pause 상태로 명령 수신 불가  
* extra 값에 다음이 전달된다.
  * extra.mode : Int, Mandatory로 스트리밍음성인식 모드 상태이다. 0은 스트리밍음성인식 해제, 1은 스트리밍 음성인식 모드이다.  
 
* 사용 예
<pre><code>
//gigagenie.voice.setStreamingRecognize
var options={};
options.mode=1;
gigagenie.voice.checkStreamingRecognize(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("Current streaming recognize mode is "+extra.mode);
  };
});
</code></pre>