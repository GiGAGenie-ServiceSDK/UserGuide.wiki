# gigagenie.voice.onSelectedIndex

## API 설명

- **음성 선택 번호 수신 API**
- [voice.setKwsVoiceRecv](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setKwsVoiceRecv) 의 음성 선택 번호 수신 설정 API 호출에 따라 사용자가 KWS 이후 발화한 번호 정보를 전달**(번호는 1-6번까지만 인식 가능함)**

<br>

## API 구조

- function callback(event)
- `event` 에 선택한 숫자를 Int로 전달

<br>

## 사용 예시

```javascript
gigagenie.voice.onSelectedIndex = function (event) {
    switch (event) {
        case 1:
            //1번 선택
            break;
        case 2:
            //2번 선택
            break;
        case 3:
            //3번 선택;
        case 4:
            //4번 선택
            break;
        default:
            break;
    }
};
```