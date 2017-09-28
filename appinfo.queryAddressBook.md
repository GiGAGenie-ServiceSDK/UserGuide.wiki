# 주소록 조회 API

<h2> gigagenie.appinfo.queryAddressBook</h2>

<p>간편송금 주소록을 조회한다. 이름으로 조회하거나, 번호로 조회한다.</p>
<ul>
<li>
<p>function queryAddressBook(options,callback)</p>
</li>
<li>
<p>options는 다음과 같다.</p>
<ul>
<li>options.queryby : Mandatory, String 이며 다음의 값을 가진다.
<ul>
<li>“byname” : 이름으로 조회</li>
<li>“list” : 등록된 모든 번호 조회</li>
</ul>
</li>
<li>options.name: Optional, String 이며 별칭 또는 실명이다. 별칭 또는 실명 중 매치되는 것을 전달한다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>404: 조회된 연락처 없음</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>result_cd가 200이면 extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.addresscnt: 조회된 address갯수</li>
<li>
extra.address : 조회된 address 리스트로 다음으로 구성된 JSON 객체 리스트이다.
<ul>
<li>nickname: String 으로 별칭이다.</li>
<li>name: String 으로 실명이다.</li>
<li>telno : 모바일 번호이다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.queryby=”bytelno”
gigagenie.appinfo.queryAddressBook(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(“Address is:”+JSON.stringify(extra.address));
    } else {
        console.log("getUserInfo fail.”);
    }
});
</code></pre>
