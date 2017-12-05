# 영상인식 정보 수신API

<h2>gigagenie.vision.onFaceAnalysisResult</h2>

<p>영상인식 서비스를 시작하면 인식 결과를 받는 Event Callback이다.</p>
<ul>
<li>
<p>gigagenie.vision.onFaceAnalysisResult 콜백 구현</p>
</li>
<li>
<p>콜백은 function callback(extra) 로 구현해야 하며 extra에는 다음의 Parameter가 전달된다.</p>
<ul>
<li>userNameList : 인식된 사용자 이름의 JSON Array(String Array)</li>
<li>userIdList : 인식된 사용자 ContainerID JSON Array(String Array)</li>
<li>userAgeList : 인식된 사용자의 연령추정 값 JSON Array(String Array)</li>
<li>userGenderList : 인식된 사용자의 성별추정 값 JSON Array (String Array 임, 값은 M이면 남, F이면 여)</li>
<li>userExpressionList: 인식된 사용자의 표정 추정 값으로JSON Array (String Array 임, 값은 Neutral, Smile, null 임)</li>
<li>userCount : 감지된 사용자 수, Number</li>
<li>envAccuracy : 정확도, Number
<ul>
<li>1: QVGA 가로(320x240)</li>
<li>2: VGA 세로(480x640)</li>
<li>3: VGA 가로(640x480)</li>
<li>4: HD (1280x720)</li>
<li>5: FHD (1920x1080)</li>
</ul>
</li>
</ul>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>gigagenie.vision.onFaceAnalysisResult=function(extra){
    for(var i=0;i&#60;userCount;i++){
        console.log(‘name:’+userNameList[i]);
        console.log(‘id:’+userIdList[i]);
        console.log(‘age:’+userAgeList[i]);
        .......
    }
});
</code></pre>