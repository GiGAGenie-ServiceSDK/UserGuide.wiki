# Foreground 함수 호출 등록

<h2> gigagenie.init.onFgCall </h2>

[init.FgCall][4.1.11] 에서 호출되기 위한 Foreground Action의 함수를 등록한다.
<ul>
<li>
<p>gigagenie.init.onFgCall 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(operation,parameters) 로 구현해야 하며 각각 호출할 때 설정한 값들이 넘겨진다.</p>
</li>
<li>사용 예</li>
<pre><code>
gigagenie.init.onFgCall=function(operation,parameters){
switch(operation){
  case ‘Greeting’:
    console.log(‘From “+parameters.myname+” Greeting”);
    break;
  case ‘Good Bye:
    console.log(‘From “+parameters.myname+” Good Bye”);
    break;
  default:
    break;
});
</code></pre>

[4.1.11]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.fgCall