# Foreground Action 확인

<h2> gigagenie.init.checkFgAction </h2>

<p>Background 에서 실행중인 웹에서 Foreground action을 조회한다.</p>
<ul>
<li>
<p>function checkFgAction(options,callback)</p>
</li>
<li>
<p>options 은 null이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 시작 성공</li>
<li>404: Foreground에서 실행중인 서비스 없음</li>
<li>500: 시스템 에러</li>
</ul>
</li>
<li>
<p>result_cd가 200인 경우 extra에 다음의 값이 전달 된다.</p>
<ul><li>extra.actionCode : Foreground에서 실행중인 actionCode</li></ul>
</li>
<li>사용 예</li>
<pre><code>//callback 방식
var options={};
gigagenie.init.checkFgAction(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("Background Service stopped”);
  };
});

</code></pre>
