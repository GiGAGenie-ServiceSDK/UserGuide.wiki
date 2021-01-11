# gigagenie.media.setOTVChannel

## API 설명

- **OTV 채널 변경 API**
- OTV 채널을 변경함
- Full Window App 에서 호출할 경우 OTV를 해당 채널로 실행되며 현재 실행중인 앱은 종료됨
- OTV 실행 중 Overlay Window App 에서 해당 API 호출시 OTV를 해당 채널로 변경함

<br>

## API 구조

- function setOTVChannel(options,callback)
- `options`
  - `channelNo`: (Mandatory, Int) 변경할 채널 번호
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.channelNo = 15;
gigagenie.media.setOTVChannel(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log('Success');
    };
});
```