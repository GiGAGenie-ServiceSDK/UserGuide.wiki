# Foreground Action 실행 

<h2> gigagenie.init.startFgAction </h2>

<p>Background 에서 실행중인 웹에서 Foreground action을 실행한다.</p>
<ul>
<li>
<p>function startFgAction(options,callback)</p>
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
<pre><code>
//callback 방식
var options={};
options.actionCode=”startForeground”;
gigagenie.init.startFgAction(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("Background Service Started”);
  };
});
</code></pre>
