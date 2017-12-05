# Channel 이벤트 수신

<h2>gigagenie.media.onChannelEvent</h2>

[media.createChannel][4.6.7] 에서 생성한 Channel의 이벤트를 수신한다.

<ul>
<li>
<p>gigagenie.media.onChannelEvent 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 한다.</p>
<ul><li>

extra는 웹 소켓 응답이 전달된다. ([Appendix][Appendix] 참고)</li><ul>
</li>
<li>
사용 예
<pre><code>
//callback 방식
gigagenie.media.onChannelEvent=function(result_cd,result_msg,extra){
        console.log('onChannelEvent extra:'+JSON.stringify(extra));
        alert('onChannelEvent extra:'+JSON.stringify(extra));
};
</code><pre>

[4.6.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel 
[Appendix]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix