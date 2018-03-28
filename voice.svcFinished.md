# 서비스종료 API

<h2> gigagenie.voice.svcFinished </h2>

<p>음성명령(닫기)이나 리모컨 나가기 키에 의한 서비스 종료 요청을 수신하거나 화면상의 ‘닫기’ 버튼 클릭 시 자체 종료처리(e.g. 앱 세션 정리)를 진행하고 종료 처리한다. 종료 요청을 수신하고 자체 종료 처리 후 서비스종료 API를 명시적으로 호출해 주어야 해당 서비스가 종료된다.</p>
<p>종료시 options.returnParent를 설정하면 RunApp 으로 실행된 경우 RunApp을 호출한 이전 앱의 actionCode로 다시 호출해준다.</p>

* function svcFinished(options,callback)
* options 은 다음과 같다.
* * options.returnParent : boolean, Optional 값으로 RunApp 에 의해 호출된 앱일 경우 종료 후 호출한 앱을 다시 실행한다. ([gigagenie.init.runApp][4.1.15] 에서 설정한 callbackParameter로 파라미터 전달)
* extra 값은 null 이다.
* 사용 예
<pre><code>//callback 방식
var options={};
options.returnParent=true;
gigagenie.voice.svcFinished(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("service finish success”);
  };
});
</code></pre>

[4.1.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.runApp