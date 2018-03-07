# 단말 등록 정보 조회

<h2> gigagenie.init.getDeviceRegInfo </h2>

<p>단말 등록 정보를 조회한다. 권한을 부여받은 appid 만 호출 가능하다. </p>
<ul>
<li>
<p>function getDeviceRegInfo(options,callback)</p>
</li>
<li>
<p>options 은 null이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 변경 성공</li>
<li>401: 권한 없음</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>result_cd가 200이면 다음의 값이 extra 객체에 전달된다.</p>
<ul>
<li>devServiceId : Device Service ID</li>
<li>userKey : 사용자 식별자</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>
var options={};
gigagenie.init.getDeviceRegInfo(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log("devServiceId:”+extra.devServiceId + userKey:” + extra.userKey + “);
  };
});
</code></pre>
