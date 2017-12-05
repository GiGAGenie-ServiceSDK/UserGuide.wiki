# Channel 제거

<h2>gigagenie.media.destroyChannel</h2>

[media.createChannel][4.6.7] 에서 생성한 Channel을 제거한다. 

<ul>
<li>
<p>function destroyChannel(options,callback)</p>
</li>
<li>
<p>options은 다음과 같다.</p>
<ul>
<li>

options.channeltype: [media.createChannel][4.6.7] 에서 생성한 channel type이다.</li>
<li>

options.sessionid : [media.createChannel][4.6.7] 에서 생성한 sessionid이다.</li>
</ul>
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
<p>사용 예 </p>
<pre><code>
//callback 방식
var options={};
options.sessionid=’12345;
gigagenie.media.destroyChannel(options,function(result_cd,result_msg,extra){
if(result_cd===200){
console.log(‘destroyChannel Success..’);
    } else {
console.log("destroyChannel Fail”);
    }
});

</code><pre>

[4.6.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel 