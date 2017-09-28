# Action 수신 API 

<h2> gigagenie.voice.onActionEvent </h2>

<p>등록된 Action 에 대한 수신 Event 이다. 등록된 Action 은 대화 SDK 를 통해서
ActionCode (대화 SDK: Intent명)가 등록되어 있어야 한다. 현재 실행중인 appid 에 대한 Action 수신시
Event 를 전달한다.</p>
<ul>
<li>
<p>gigagenie.voice.onActionEvent 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 하며 extra 에는 actioncode 와
actionpath 및 parameter 가 전달된다.</p>
<ul>
<li>actioncode : 발화 Intent 와 동일</li>
<li>actionpath : 등록한 이동 Path</li>
<li>voiceid : 화자인식된 ContainerID 값(인식 안된 경우 “UNKNOWN”, 화자식별등록이 안되어 있으면 “NONE” 전달)</li>
<li>uword : 발화한 문구</li>
<li>parameter : 대화서버에서 전달하는 parameter JSON 값</li>
</ul>
</li>
<li>
<p>onActionEvent 콜백이 정의되지 않으면 해당 actionpath 로 자동 이동한다.</p>
</li>
<li>
<p>사용 예</p>
</li>
</ul>

<pre><code>gigagenie.voice.onActionEvent=function(extra){
    switch(extra.actioncode){
        case ‘QueryHello’:
            //QueryHello 처리
            break;
        case ‘QueryWorld’:
            //QUeryWorld 처리
            break;
        default:s
            break;
});
</code></pre>
