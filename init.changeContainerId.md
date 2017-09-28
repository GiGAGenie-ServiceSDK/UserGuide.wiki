# 화자인식된 ContainerId로 변경

<h2> gigagenie.init.changeContainerId</h2>

<p>화자인식된 ContainerId로 App 실행 환경을 변경한다. 가장 최근에 화자 인증된 ContainerId로만 변경 가능하다. ContainerID 로 변경하면 변경한 ContainerID의 AuthKey 와 AppData 를 조회 가능하며 변경된 ContainerID의 User에 대한 userNickName 과 비밀번호 설정 유무로 조회된다.</p>
<ul>
<li>
<p>function changeContainerId(options,callback)</p>
</li>
<li>
<p>options 은 다음과 같이 설정한다.</p>
<ul>
<li>options.containerId : 변경하고자 하는 ContainerId</li>
</ul>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
</li>
<ul>
<li>200: 변경 성공</li>
<li>404: 화자인증된 ContainerId가 아님</li>
<li>500: 시스템 Error</li>
</ul>
<li>
<p>사용 예 </p>
</li>
</ul>

<pre><code>//callback 방식
var options={};
options.containerId=”asdnblkb1231lkj3nrlkjlkjsfsdf”;
gigagenie.init.changeContainerID(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log("containerID changed”);
    };
});

//promise 방식
var options={};
options.containerId=”asdnblkb1231lkj3nrlkjlkjsfsdf”;
gigagenie.init.changeContainerId(options).then(function(extra){
    console.log("containerid changed”);
}).catch(function(result_cd,result_msg,extra){
    console.log(“containerid change fail”);
})
</code></pre>
