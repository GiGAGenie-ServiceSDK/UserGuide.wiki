# 음성인식 도메인 설정 API

## gigagenie.voice.setVoiceRecogDomain

기가지니의 음성인식을 위한 도메인을 설정한다. 앱이 다시 시작되거나, 로드되는 페이지가 바뀔 경우 그리고 5분이 지나면 공통으로 초기화 된다. 특정 시간이 지나서 초기화 되는 경우 [voice.onVocDomainTimeout](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVocDomainTimeout) 이 발생한다.

- function setVoiceRecogDomain
- options는 다음과 같이 설정한다.
  - options.domainCode = 0: 공통
  - options.domainCode = 1: 금융
  - options.domainCode = 2: 비밀번호
  - options.domainCode = 3: 전화번호
- result_cd에 다음의 값이 전달된다.
  - 200: 성공
  - 500: 시스템 에러
- Extra는 null이다.
- 사용 예

```
//callback 방식
var options={};
options.domainCode=1;
gigagenie.voice.setVoiceRecogDomain(options,function(result_cd,result_msg,extra){
    if(result_cd===200){
        console.log("Keyword setting is success.");
    };
});
```