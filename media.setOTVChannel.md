# OTV 채널 변경

<h2>gigagenie.media.setOTVChannel</h2>

OTV 채널을 변경한다. Full Window App 에서 호출할 경우 OTV를 해당 채널로 실행되며 현재 실행중인 앱은 종료 된다. OTV가 실행되어 있는 경우 Overlay Window App 에서 호출하는 경우 OTV는 해당 채널로 변경된다. 

<ul>
<li>
<p>function setOTVChannel(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같다.</p>
<ul>
<li>channelNo: Number값으로 변경할 채널 정보이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li><p>extra값은 null이 전달된다.</p>
</li>
<li>
<p>사용 예 </p>
<pre><code>
//callback 방식
var options={};
options.channelNo=15;
gigagenie.media.setOTVChannel(options,function(result_cd,result_msg,extra){
  if(result_cd===200){
    console.log(‘Success’);
  };
});
</code><pre>
