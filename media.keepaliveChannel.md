# Channel 연결 유지

<h2>gigagenie.media.keepaliveChannel</h2>

<p>

`createChannel` 에서 Channel 연결을 유지한다. 설정하지 않을 경우 70초 후 연결이 해제된다. (권장 : 40 ~ 60초 설정) </p>
<ul>
<li>
<p>function keepaliveChannel(options,callback)</p>
</li>
<li>
<p>options 은 null이다.</p>

<li>result_cd 는 다음과 같이 정의된다.
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>

<li>
<p>extra값은 null이다.</p>
</li>

<li>
<p>사용 예</p>
</li>
</ul>

~~~
//callback 방식
var ticker = 0;
setInterval(function(){
ticker++;
     if(ticker % 30 ===7){ //30초마다 전송
         console.log('keepalive:'+ticker); 
         gigagenie.media.keepaliveChannel(null,function(result_cd,result_msg,extra){
             console.log("keepaliveChannel");
         });
     }
},1000);
~~~