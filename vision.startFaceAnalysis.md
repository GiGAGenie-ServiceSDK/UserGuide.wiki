# 영상인식 서비스 시작

<h2>gigagenie.vision.startFaceAnalysis</h2>

<p>

Camera 가 부착된 GiGA Genie에서 영상인식 서비스를 시작한다. 영상인식 서비스가 시작되면 [vision.onFaceAnalysisResult][4.8.3] 에 영상인식정보 Event가 올라온다.</p>
<ul>
<li>
<p>function startFaceAnalysis(options,callback)</p>
</li>
<li>
<p>options는 null이다.</p>
</li>
<li>
<p>result_cd 는 다음과 같이 정의된다.</p>
<ul>
<li>200: 성공</li>
<li>500: 시스템 Error</li>
</ul>
</li>
<li>
<p>extra값은 null이다.</p>
</li>
<li>
<p>사용 예 </p>
</li>
</ul>
<pre><code>//callback 방식
gigagenie.vision.startFaceAnalysis(null,function(result_cd,result_msg,extra){
    if(result_cd===200){
	console.log("startFaceAnalysis Success”);
    } else {
	console.log("startFaceAnalysis Fail”);
    }
});
</code></pre>

[4.8.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.onFaceAnalysisResult