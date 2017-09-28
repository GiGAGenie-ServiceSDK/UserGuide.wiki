# 앱 설정 정보 조회

<h2> gigagenie.admin.getAppSetFlag</h2>

<p>특정 앱의 상세 정보(인증, 데이터유무)를 조회한다. ktadmin 권한을 가진 appid만 호출 가능하다.</p>
<ul>
<li>
<p>function getDetailInfo(options,callback)</p>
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
<p>result_cd가 200일 경우 다음의 extra값이 전달된다.</p>
<ul>
<li>extra.authkeyflag : boolean 으로 AuthKey가 설정되어 있으면 true, 아니면 false 이다.</li>
<li>extra.dataflag : boolean 으로 해당 appId로 데이터가 저장되어 있으면 true, 그렇지 않으면 false 이다.</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
options.appid=’X0000000’;
gigagenie.admin.getAppSetFlag(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        if(extra.authkeyflag) console.log("AuthKey exists”);
	if(extra.authkeyflag) console.log("App Data exist”);
    } else {
	console.log("getAppSetFlag Fail”);
    }
});
</code></pre>
