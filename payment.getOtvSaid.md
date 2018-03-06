# OTV 가입 정보 조회

<h2> gigagenie.payment.getOtvSaid</h2>

<p>OTV 가입자의 SAID를 조회한다. 권한이 있는 appid 만 조회 가능하다. (사업 제휴 및 약관동의 등이 필요함)</p>
<ul>
<li>
<p>function getOtvSaid(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>401: 권한 없음</li>
<li>404: SAID 존재하지 않음(미가입자)</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>extra값은 200일 경우 다음이 전달된다.</p>
<ul>
<li>extra.said : otv said 값</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
gigagenie.payment.getOtvSaid(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log(‘SAID::’+extra.said);    
  } else {
    console.log("reqPayToken Fail”);
  }
});
</code></pre>