# 다른 App 호출

<h2> gigagenie.init.runApp </h2>

<p>다른 app 을 호출한다. 호출 대상 appid를 알고 있어야 한다. 호출시 현재 실행되는 앱은 중지된다.</p>
<ul>
<li>
<p>function runApp(options,callback)</p>
</li>
<li>
<p>options 은 다음으로 전달한다.</p>
<ul>
<li>options.operation : String, Mandatory 로 전달하고자 하는 operation (사용자 정의)</li>
<li>options.parameters : JSONObject, Optional 이며 Key:Value로만 구성되어야 한다. 호출되는 URL에 get parameter로 값을 전달한다.</li>
<li>options.callbackParameter : JSON Object, Optional 로 RunApp 으로 호출한 앱이 종료시 runParent 옵션으로 종료할 경우 runApp 을 실행한 앱으로 전달할 파라미터이다.</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 호출 성공</li>
<li>500: 시스템 에러</li>
</ul>
</li>
<li>사용 예</li>
<pre><code>
var options={};
options.appid="A0000006"; //수정하고 사용하세요.
options.actioncode="test"; //수정하고 사용하세요.
var parameters={reqParam:'reqParam'}; //수정하고 사용하세요.
options.parameter=parameters;
options.callbackParameter={param1:'hello'};
gigagenie.init.runApp(options,function(result_cd,result_msg,extra){
  console.log("gigagenie.init.runApp - result_cd:"+result_cd);
  console.log("gigagenie.init.runApp - result_msg:"+result_msg);
  console.log("gigagenie.init.runApp - extra:"+JSON.stringify(extra));
});
</code></pre>
