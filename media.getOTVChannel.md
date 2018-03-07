# OTV 채널 조회

<h2>gigagenie.media.getOTVChannel</h2>

현재 시청중인 OTV 채널을 조회한다. Overlay Window 가 적용된 appid 만 이용 가능하다. 

<ul>
<li>
<p>function getOTVChannel(options,callback)</p>
</li>
<li>
<p>options은 null 이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>406: OTV가 실행중이 아님</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li><p>extra값은 200일 경우 다음이 전달된다.</p>
<ul>
<li>extra.channelNo: String으로 Channel 번호이다. (채널 시청/독립형 앱 실행 상태가 아닌 경우 null)</li>
<li>extra.channelName: String으로 채널 이름이다. (채널 시청/독립형 앱 실행 상태가 아닌 경우 null)</li>
</ul>
</li>
<li>
<p>사용 예 </p>
<pre><code>
//callback 방식
var options={};
gigagenie.media.getOTVChannel(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log(‘channelNo:’+extra.channelNo);
    console.log(‘channelName:’+extra.channelName);
  };
});
</code><pre>
