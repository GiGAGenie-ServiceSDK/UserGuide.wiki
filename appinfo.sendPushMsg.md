# Push 보내기 API

<h2> gigagenie.appinfo.sendPushMsg </h2>

<p>해당 GiGA Genie 에 등록된 GiGA Genie Companion App 에 Push 메시지를 보낸다.
Push 메시지는 모바일 단말에 푸시 팝업이 보여지며 해당 팝업 클릭시 해당
msg(URL)로 모바일 단말의 웹브라우저를 실행시킨다.</p>

**※ 주의 ※**  
기가지니 단말과 기가지니 앱이 **페어링 되어 있어야 가능합니다.**  
페어링이 되어 있지 않을 경우 페어링 요청하는 팝업을 띄워 주세요.  
페어링 유무는 [appinfo.getUserInfo](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getUserInfo)의 `extra.registwithapp`으로 확인하실 수 있습니다. 

<ul>
<li>
<p>function sendPushMsg(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같다.</p>
<ul>
<li>options.target : String, Mandatory 로 다음을 설정한다.<ul>
<li>COMP_APP: 해당 G-Box 에 연계된 Companion App 을 타겟으로 한다.</li>
</ul>
</li>
<li>options.msgtype: String, Mandatory 로 다음을 설정한다.<ul>
<li>EXEC_WEB : Web Browser 의 URL 에 해당 msg 를 전달-실행한다.</li>
<li>EXEC_CALL : 모바일 통화연결 요청 Push 를 전송한다.</li>
<li>EXEC_TONE : 화자식별/ 등록 요청한다. </li>
<li>EXEC_AGREE: 기가지니 홈 화면으로 이동하는 Push를 보낸다. </li>
<li>EXEC_BANK: 기가지니앱 뱅크 화면으로 이동하는 Push를 보낸다. </li>
</ul>
</li>
<li>options.msg : String, Mandatory로 보내고자 하는 msg이다. EXEC_WEB 의 경우 web url 을, EXEC_CALL 의 경우 통화에 설정할 전화번호를 설정한다.</li>
<li>options.popuptext : String, Optional 로 팝업 문구이다. (android만 적용됨), null일 경우 Default 메시지가 전달된다.</li>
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
<p>사용 예</p>
</li>
</ul>
</blockquote>
<pre><code>//callback 방식
var options={};
options.target=’COMP_APP’;
options.msgtype=’EXEC_WEB’;
options.msg=’http://hello.world/hello?msg=world’;
gigagenie.appinfo.sendPushMsg(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;Sending Push msg to companion app is Success&quot;);
    } else {
        console.log(&quot;Sending Push msg to companion app Set is fail.&quot;);
    }
});
//promise 방식
var options={};
options.target=’COMP_APP’;
options.msgtype=’EXEC_WEB’;
options.msg=’http://hello.world/hello?msg=world’;
gigagenie.appinfo. sendPushMsg (options).then(function(extra){
        console.log(&quot;Sending Push msg to companion app is Success&quot;);
}).catch(function(result_cd,result_msg,extra){
        console.log(&quot;Sending Push msg to companion app Set is fail.&quot;);
})
</code></pre>