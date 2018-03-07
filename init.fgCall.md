# Foreground 함수 호출

<h2> gigagenie.init.fgCall </h2>

<p>Background Action 에서 Foreground 에 등록된 gigagenie.init.onFgCall 함수를 호출한다. Foreground에 등록된 함수가 없으면 아무 동작을 하지 않는다.</p>
<ul>
<li>
<p>function fgCall(options,callback)</p>
</li>
<li>
<p>options 은 다음으로 전달한다.</p>
<ul>
<li>options.operation : String, Mandatory 로 전달하고자 하는 operation (사용자 정의)</li>
<li>options.parameters : JSON Object 로 operation에 전달하고자 하는 parameter(사용자 정의)</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 호출 성공</li>
<li>404: Foreground에서 실행중인 action 없음</li>
<li>500: 시스템 에러</li>
</ul>
</li>
<li>사용 예</li>
<code><pre>//callback 방식
var options={};
options.operation=”Greeting”;
options.parameters={myname:’Kim”};
gigagenie.init.fgCall(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("FgCall transferred”);
  };
});
</code></pre>
