# 앱인증정보 조회

<h2>gigagenie.admin.getAuthAppList</h2>

<p>AuthKey가 설정된 앱 리스트를 조회한다. ktadmin 권한을 가진 appid만 호출 가능하다.</p>
<ul>
<li>
<p>function getAuthAppList(options,callback)</p>
</li>
<li>
<p>options는 null이다.</p>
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
<li>extra.appidlist : String Array로 AuthKey 가 설정된 appid 리스트 JSON Object 이다.</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
gigagenie.admin.getAuthAppList(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        var appidlist=extra.appidlist;
        for(var i=0;i&#60;appidlist.length;i++) console.log(appidlist[i]);
    } else {
	console.log("getAppSetFlag Fail”);
    }
});
</code></pre>