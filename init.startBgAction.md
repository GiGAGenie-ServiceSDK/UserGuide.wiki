# Background Action실행 

<h2> gigagenie.init.startBgAction </h2>

<p>Full/Overlay ActionCode에서 실행중인 웹에서 Background Action 을 실행한다. 기존에 Background에서 실행되고 있는 action이 있으면 중지되고 새로운 action으로 실행된다. </p>
<ul>
<li>
<p>function startBgAction(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.actionCode : String, Optional로 실행하고자 하는 actionCode</li>
<li>options.serviceOptions : Key-Value 형태의 JSON 객체로 action 실행시 get parameter로 전달하고자 하는 옵션값이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 시작 성공</li>
<li>404: 해당 actionCode가 존재하지 않음</li>
<li>405: Background 로 동작하는 actionCode아님</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
<code><pre>
//callback 방식
var options={};
options.actionCode=”startBackground”;
gigagenie.init.startBgAction(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("Background Service Started”);
  };
});
</code></pre>
