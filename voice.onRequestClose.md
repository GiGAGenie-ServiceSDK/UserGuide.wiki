# gigagenie.voice.onRequestClose

## API 설명

- **서비스 종료 수신 API**
- 음성 명령(종료, 닫기 발화에 따른)과 리모컨 나가기 키 클릭시 서비스 종료 이벤트를 전달
- `onRequestClose` 콜백에서 종료 처리를 할 경우 마지막에 `gigagenie.voice.svcFinished` 를 호출해야 함

<br>

## API 구조

- function callback()

<br>

## 사용 예시

```javascript
gigagenie.voice.onRequestClose = function () {
    // 필요한 경우 3rd party 내부 웹 서비스 종료 처리가 선행되어야 함
    gigagenie.voice.svcFinished(null, function (result_cd, result_msg, extra) {
    });
};
```

활용 예제는 [(GiGA Genie 구구단)](https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine)에서 확인 가능합니다.