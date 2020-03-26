# 화자식별 목소리 등록 이벤트 수신API

<h2> gigagenie.voice.onRegToneResults </h2>

화자인식(식별/인증) 목소리 등록 요청 Push 를 보내고 해당 결과를 수신하는 콜백이다. 

* gigagenie.voice.onRegToneResults 콜백 구현  
* 콜백은 function callback(extra) 로 구현해야 하며 extra이는 다음의 값이 전달된다.  
  * extra.regResult: String, Mandatory 로 등록 이벤트 이다. 다음의 값을 가진다
  * extra.regEvent=”01”: (화자식별) 목소리 등록 모드
  * extra.regEvent=”03”: (화자식별) 목소리 종료 모드
  * extra.regEvent=”04”: (화자식별) 목소리 취소 모드
  * extra.regEvent=”11”: (화자인증) 목소리 등록 모드
  * extra.regEvent=”13”: (화자인증) 목소리 종료 모드
  * extra.regEvent=”14”: (화자인증) 목소리 취소 모드  

* 사용 예

<pre><code>//callback 방식
gigagenie.voice.onReqToneResult=function(extra){
    if(extra.reqEvent===”01”){
    } else if ( …………….
       ….
    }
});
</code></pre>