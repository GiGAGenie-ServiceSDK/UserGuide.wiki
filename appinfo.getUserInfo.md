# User 정보 조회 API

<h2> gigagenie.appinfo.getUserInfo</h2>

<p>현재 ContainerID에 대한 User 정보를 조회한다.</p>
<ul>
<li>
<p>function getUserInfo(options,callback)</p>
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
<p>result_cd가 200이면 extra 값에 다음이 설정되어 전달된다.</p>
<ul>
<li>extra.usernickname : 사용자 닉네임 String</li>
<li>extra.ispin : 유저 비밀번호 설정 여부 Number (0은 미설정, 1은 설정)</li>
<li>extra.kwsid : 호출어 설정 값 String (이 값은 containerid 전환에 영향을 받지 않으며, 기가지니 단말에 설정된 사용자의 kwsid 값이 넘겨진다.)</li>
<li>extra.regspeaker: 화자식별 목소리 등록 여부, Number (0은 미등록, 1은 등록) (이 값은 containerid 전환에 영향을 받지 않으며, 기가지니 단말에 설정된 사용자의 regspeaker 값이 넘겨진다.)</li>
<li>extra.regauthspeaker: 화자인증 목소리 등록 여부, Number (0은 미등록, 1은 등록) (이 값은 containerid 전환에 영향을 받지 않으며, 기가지니 단말에 설정된 사용자의 regspeaker 값이 넘겨진다.)</li>
<li>extra.registwithapp : boolean 값으로 기가지니 앱과 페어링 되었는지 확인할 수 있는 값이다. true 이면 기가지니 앱과 페어링(유저 등록) 되어 있는 경우이고, false 이면 기가지니 앱과 페어링 되어 있지 않은 경우이다.</li>
<li>extra.telavailable : boolean 값으로 true 이면 기가지니로 전화 통화가 가능하며 false 이면 기가지니에서 전화 통화가 불가능하다.</li>
<li>extra.otvavailable : boolean 값으로 true 이면 기가지니에서 OTV 이용이 가능하며, false 이면 OTV 이용이 불가능하다.</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.appinfo. getUserInfo (null,function(result_cd,result_msg,extra){
    if(result_cd===200){
    var usernickname=extra.usernickname;
    var kwsid=extra.kwsid;
    var ispin=extra.ispin;
    var regspeaker=extra.regspeaker
    console.log("UserNickName:”+usernickname+” kwsid:”+kwsid+” regspeaker:”+regsepaker);
        if(ispin) console.log(“ispin is true”);
        else console.og(“ispin is false”);
    } else {
        console.log("getUserInfo fail.”);
    }
});

</code></pre>
