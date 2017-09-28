# OTV 결제 인증-토큰 요청

<h2> gigagenie.payment.otvReqPayTokenWithAuth</h2>

<p>OTV 결제 토큰을 요청한다. 결제가 불가능한 경우(목소리 미등록, OPAY 회원 미가입 등등)의 경우 해당 인증-가입 단계를 진행하고 결제 토큰 발급이 된다.</p>
<ul>
<li>
<p>function otvReqPayTokenWithAuth(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.homeShoppingCode : String, Mandatory제휴사 코드</li>
<li>options.payOption: Number, Mandatory 인증방법(1: 리모콘, 2: 음성)</li>
<li>options.packageName: String, Mandatory제휴사 패키지 이름</li>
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
<p>extra값은 200일 경우 다음이 전달된다.</p>
<ul>
<li>extra.reqResult: String 으로 인증 결과가 전달된다.</li>
<li>extra.purchaseAuthToken : OTV 결제 토큰</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
var options={};
options.homeShoppingCode=’1111111111’;
options.payOption=2;
options.packageName=’aksdnalsd’;
gigagenie.payment.reqPayTokenWithAuth(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        if(extra.reqResult==’Success’){
            console.log(‘PayToken:’+extra.purchaseAuthToken);
        }
    } else {
        console.log("reqPayToken Fail”);
    }
});
</code></pre>