# Channel 이벤트 수신 

<h2>gigagenie.media.onChannelEvent</h2>

<p>

`createChannel` 에서 생성한 Channel의 이벤트를 수신한다.</p>
<ul>
<li>
<p>gigagenie.media.onChannelEvent 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 한다.</p>
<ul>
<li> extra는 웹 소켓 응답이 전달된다. (웹 소켓 이용방법 참고)</li>
</ul>

<li>
<p>사용 예</p>
</li>
</ul>

~~~
//callback 방식
gigagenie.media.onChannelEvent=function(result_cd,result_msg,extra){
        console.log('onChannelEvent extra:'+JSON.stringify(extra));
};
~~~