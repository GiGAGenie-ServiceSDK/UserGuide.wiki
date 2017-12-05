# Channel 연결 유지

<h2>gigagenie.media.keepaliveChannel</h2>

[media.createChannel][4.6.7] 에서 생성한 Channel 연결을 유지한다. 설정하지 않을 경우 70초 후 연결이 해제된다.

<ul>
<li>
<p>function keepaliveChannel(options,callback)</p>
</li>
<li>
<p>options 은 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li><p>extra값은 null이다.</p></li>
<li>
사용 예
<pre><code>
//callback 방식
var ticker = 0;
setInterval(function(){
ticker++;
     if(ticker % 30 ===7){
         console.log('keepalive:'+ticker); 
         gigagenie.media.keepaliveChannel(null,function(result_cd,result_msg,extra){
             console.log("keepaliveChannel");
         });
     }
},1000);
</code><pre>

[4.6.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel 