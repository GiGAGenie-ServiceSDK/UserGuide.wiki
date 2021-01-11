# gigagenie.media.getOTVChannel

## API 설명

- **OTV 채널 조회 API**
- 현재 시청중인 OTV 채널을 조회함
- Overlay Window 가 적용된 appid 만 이용 가능 

<br>

## API 구조

- function getOTVChannel(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 성공
  - `406`: OTV 실행 중이 아님
  - `500`: 시스템 Error
- `extra`
  - `channelNo`: (String) Channel 번호(채널 시청/독립형 앱 실행 상태가 아닌 경우 null)
  - `channelName`: (String) 채널 이름(채널 시청/독립형 앱 실행 상태가 아닌 경우 null)

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
gigagenie.media.getOTVChannel(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("channelNo: " + extra.channelNo);
        console.log("channelName: " + extra.channelName);
    };
});
```