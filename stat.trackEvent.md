# Event Tracking API 

<h2>Tracking 하고자 하는 Event를 설정한다.</h2>

* function trackEvent(options,callback)  
* options 은 다음과 같다.  
  * eventTime: String, Mandatory로 이벤트 기록 시간(클라이언트쪽)이다. YYYYMMdd24hhmmssSSSS 형식으로 201802071243000000 을 예로 들 수 있다.
  * eventName : String, Mandatory로 이벤트 이름이다.
  * eventCategory: String, Mandatory로 이벤트 분류코드이다.
  * eventAdditionalInfo: JSONArray, Optional로 이벤트에  추가 정보이다. 다음의 JSON 객체로 구성되어야 한다.
    * name: 추가정보 key 이름
    * value: 추가 정보 value
  * eventWeight : Number, Optional 로 이벤트 가중치이다. 없을 경우 100(기본 가중치) 이다.  
* result_cd 는 다음과 같이 정의된다.  
  * 200: 성공
  * 500: 시스템 Error  
* extra는 null이다.  
* 사용 예  
<pre><code>
//callback 방식
var options={}
options.eventName=’view’;
options.Category=’media’;
options.AdditionalInfo=[{name:’mediaId’,value:’MEDIA_ID_1234123’}];
options.eventWeight=100;

gigagenie.stat.trackEvent(options,function(result_cd,result_msg,extra){
if(result_cd===200){
        console.log(‘trackEvent Success’);
    } 
});
</code></pre>
