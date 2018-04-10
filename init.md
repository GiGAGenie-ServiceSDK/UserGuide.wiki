# API 초기화

<h2> gigagenie.init </h2>

<p>GiGA Genie Service API를 초기화 한다. GiGA Genie Service API를 이용하기 위해서는 API 초기화가 반드시 진행되어야 한다. Init 이 성공하지 않은 경우 다른 API가 호출되지 않으며, 다른 API 호출시 406 오류로 리턴한다.</p>
<ul>
<li>
<p>function init(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>
<p>options.apikey : String, Mandatory이며 개발자 사이트에서 받은 apikey 를 설정해야 하며, 등록된 apikey가 아닌 경우에는 오류가 발생한다.</p>
</li>
<li>
<p>options.keytype : String, Mandatory 이며 api key 유형으로 다음의 유형을 지원한다.</p>
<ul>
<li> options.keytype="GBOXDEVM" : G-Box 개발 키 (개발자모드가 설정되어 있어야 합니다.)</li>
<li>options.keytype="GBOXCOMM" : G-Box 상용 키</li>
</ul>
</ul>
</li>
<li>
<p>result_cd 가 200으로 initialization 이 성공하지 않았을 경우 API는 동작하지 않는다. API 사용전에 callback에서 result_cd 가 200으로 리턴했는지 확인해야 한다.</p>
</li>
<li>
<p>result_cd가 200인 경우 다음의 값이 전달된다.</p>
<ul>
<li>extra.sdkversion : String, Mandatory로 이용가이드 버전이 전달된다.</li>
<li>extra.devicetype : String, Mandatory로 디바이스 유형이 전달된다. 디바이스 유형은 다음과 같다. (sdkversion 1.4에서 지원)
<ul><li>extra.devicetype === ”GGENIE” : 기가지니</li>
<li>extra.devicetype === "GGENIE2" : 기가지니2</li>
<li>extra.devicetype === "GGENIELTE" : 기가지니LTE</li>
</ul></li>
<li>extra.displayflag : String, Mandatory로 해당 디바이스가 화면을 지원하는지 여부를 전달한다. “Y” 의 경우 display 가 지원되며, “N”의 경우 display가 지원되지 않는다. </li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.apikey=&quot;asdnblkb1231lkj3nrlkjlkjsfsdf&quot;;
options.keytype=&quot;GBOXDEVM&quot;; // 개발자 모드를 설정하고 사용하세요.  
//options.keytype=&quot;GBOXCOMM&quot;; // 개발자센터에서 승인이 되어야 사용하실 수 있습니다.  
gigagenie.init(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log(&quot;initialize success&quot;);
    };
});
</code></pre>

<p> 활용 예제는 <a href="https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine">(GiGA Genie 구구단)</a>에서 확인 가능합니다</p>