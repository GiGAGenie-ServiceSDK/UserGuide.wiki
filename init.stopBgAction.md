# Background Action 중지

<h2> gigagenie.init.stopBgAction </h2>

<p>Full/Overlay ActionCode에서 실행중인 웹에서 실행중인 Background Action 을 중지한다.</p>
<ul>
<li>
<p>function stopBgAction(options,callback)</p>
</li>
<li>
<p>options 은 null이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 시작 성공</li>
<li>500: 시스템 에러</li>
</ul>
</li>
<li>사용 예</li>
<code><pre>//callback 방식
var options={};
gigagenie.init.stopBgAction(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("Background Service stopped”);
  };
});
</code></pre>
