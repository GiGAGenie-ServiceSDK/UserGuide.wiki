# 앱설정 데이터 삭제

<h2> gigagenie.admin.delAppData</h2>

<p>AuthKey가 설정된 앱 리스트를 조회한다. ktadmin 권한을 가진 appid만 호출 가능하다.</p>
<ul>
<li>
<p>function delAppData(options,callback)</p>
</li>
<li>
<p>options는 다음과 같다.</p>
<ul>
<li>options.appid : String, Mandatory로 조회하고자 하는 appId이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>extra는 null이다.</p>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
options.appid=”X0000000”;
gigagenie.admin.delAppData(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
	console.log("delAppData Success”);
    } else {
	console.log("delAppData Fail”);
    }
});
</code></pre>