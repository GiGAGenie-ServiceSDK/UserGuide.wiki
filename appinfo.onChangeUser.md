# 계정변경 Event 수신

## ~~gigagenie.appinfo.onChangeUser~~ _(Deprecated)_

계정변경 이벤트를 수신한다. 3rd Party App 이 실행중일 때, 발화로 계정변경을 하였을 경우 이벤트가 전달된다. [init.changeContainerId][4.1.2] 실행시에 본 이벤트는 발생하지 않는다. 다음의 콜백 함수를 구현한다.
<ul>
<li>
<p>gigagenie.appinfo.onChangeUser 콜백 구현</p>
</li>
<li>
<p>콜백은 function(extra) 로 구현해야 하며 extra에는 다음의 Parameter가 전달된다.</p>
<ul>
<li>
extra.changedContainerId : String, Mandatory로 변경된 계정의 ContainerId
</li>
<li>
extra.eventType : String, Mandatory로 계정변경 유형이다. 계정 변경 또는 계정 변경은 1, 계정 등록 해제는 0으로 전달된다. (페어링 해제의 경우 등록된 사용자가 없다. ContainerId는 Mac-Id 기반으로 생성됨)
</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
gigagenie.appinfo.onChangeUser=function(extra){
    console.log('Changed User:'+extra.changedContainerId);
});
</code></pre>

[4.1.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.changeContainerId