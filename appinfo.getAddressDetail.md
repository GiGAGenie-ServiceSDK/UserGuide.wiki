# 우리집 상세 주소 조회 API

<h2> gigagenie.appinfo.getAddressDetail</h2>

<p>GiGA Genie 에 설정된 우리집 주소를 조회한다. 우리집 주소는 Companion App 에서 설정한 주소 정보이다. userinfo 권한이 있는 appid 만 호출 가능하다.</p>
<ul>
<li>
<p>function getAddressDetail(options,callback)</p>
</li>
<li>
<p>options는 null이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>404: 저장된 주소값 없음</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>result_cd가 200이면 extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.address : 우리집 주소로 설정된 주소 String</li>
<li>extra.subaddress: 상세 주소 String (없으면 전달 안됨)</li>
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

<pre><code>//callback 방식
gigagenie.appinfo.getAddress(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
        var address=extra.address;
        var subaddress=extra.subaddress;
        console.log("GiGA Genie Home Address=”+address+” “+subaddress);
        console.log(“WGS84 X:”+extra.gpsX+” WGS84 Y:”+extra.gpsY);
        console.log(“GRS80 X:”+extra.posX+” GRS80 Y:”+extra.posY);
    else if(result_cd===404){
        var address=extra.address;
        console.log("Address is not found”);
    } else {
        console.log("Getting Home Address fail.”);
    }
});
</code></pre>
