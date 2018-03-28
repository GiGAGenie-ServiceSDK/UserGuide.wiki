# KWS 상태 변경

<h2>gigagenie.voice.setKwsStatus</h2>

KWS 활성화 상태를 변경한다. 비활성화 상태에서 앱이 종료되면 kws 가 자동 활성화 된다

* Function setKwsStatus(options,callback)  
* options 은 다음과 같다  
  * options.mode=0 : kws를 활성화 시킨다.
  * options.mode=1: kws를 비활성화 시킨다.  
* result_cd에 다음의 값이 전달된다.
  * 200 : 모드 조회 성공
  * 400 : 파라미터 설정 에러
  * 500 : 시스템 오류  
* extra 값은 null이다.  
* 사용 예
<pre><code>
var options={};
options.mode=0;
gigagenie.voice.setKwsStatus(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("KWS Status Changed”);
  };
});
</code></pre>