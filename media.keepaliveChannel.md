# gigagenie.media.keepaliveChannel

## API 설명

- **Channel 연결 유지 API**
- `media.createChannel` 에서 생성한 Channel 연결을 유지함
- <u>**설정하지 않을 경우 70초 후 연결을 해제함**</u>

<br>

## API 구조

- function keepaliveChannel(options,callback)
- `options`
  - null
- `result_cd`
  - 200: 성공
  - 500: 시스템 Error
- `extra`
  - null

<br>

## 사용 예시

```js
// callback 방식
var ticker = 0;
setInterval(function () {
    ticker++;
    if (ticker % 30 === 7) {
        console.log('keepalive:' + ticker);
        gigagenie.media.keepaliveChannel(null, function (result_cd, result_msg, extra) {
            console.log("keepaliveChannel");
        });
    }
}, 1000);
```