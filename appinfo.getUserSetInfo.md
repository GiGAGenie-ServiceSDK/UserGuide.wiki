# User 설정 정보 조회 API

<h2> gigagenie.appinfo.getUserSetInfo</h2>

<p>User가 설정한 정보를 조회한다. 이 정보는 Companion App 에서 기가지니 사용자의 주문 등을 위해서 입력한 정보(이름, 전화번호, 상세 주소값)이다. 이 값은 containerid 전환에 영향을 받지 않는다.</p>
<ul>
<li>
<p>function getUserSetInfo(options,callback)</p>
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
<p>result_cd가 200이면 extra 값에 다음이 설정되어 전달된다. 사용자가 설정한 정보가 없으면 null 이 전달된다.</p>
<ul>
<li>extra.name : 사용자 이름</li>
<li>extra.telno : 사용자 전화번호</li>
<li>extra.address : 사용자 주소(동단위)</li>
<li>extra.subaddress : 상세 주소</li>
<li>extra.gpsX: WGS84 경도 좌표</li>
<li>extra.gpsY: WGS84 위도 좌표</li>
<li>extra.posX : GRS80(UTM-K) 경도 좌표</li>
<li>extra.posY : GRS80(UTM-K) 위도 좌표</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>gigagenie.appinfo.getUserSetInfo (null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        var username=extra.name;
        var telno=extra.telno;
        var address=extra.address;
        console.log("Name:”+username+” telno:”+telno+” address:”+address);
     } else {
        console.log("getUserInfo fail.”);
    }
});
</code></pre>
