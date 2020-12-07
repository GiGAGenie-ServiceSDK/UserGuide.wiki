# gigagenie.voice.onVocDomainTimeout

## API 설명

- **도메인 설정 타임아웃 Event API**
- [voice.setVoiceRecogDomain](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setVoiceRecogDomain) 에서 공통 도메인 이외의 도메인 설정에 대한 유효 시간 만료를 알려주는 이벤트
- 공통 도메인 설정의 경우 타임아웃 이벤트가 발생하지 않음

<br>

## API 구조

- function callback(extra)
- `extra`
  - `flag`: (boolean) timeout인 경우 true가 전달된다.

<br>

## 사용 예시

```javascript
// callback
gigagenie.voice.onVocDomainTimeout = function (extra) {
    console.log("onVocDomainTimeout Occurred");
};
```

