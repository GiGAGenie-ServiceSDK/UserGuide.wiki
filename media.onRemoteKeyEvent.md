# gigagenie.media.onRemoteKeyEvent

## API 설명

- **리모컨 키 이벤트 수신 API**
- JS Keycode가 없는 리모컨 키 이벤트를 수신함
- JS Keycode는 [리모컨 Key Code 가이드](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/참고사항#리모컨-key-code-가이드) 참고

<br>

## API 구조

- function callback(extra)
- `extra`
  - `key`: (String) Keycode value
    - ◀: "prev"
    - ▶: "next"
    - \* : "asterisk"
    - \# : "sharp"

<br>

## 사용 예시

```javascript
// callback 방식
gigagenie.media.onRemoteKeyEvent = function (extra) {
    console.log("Getting onRemoteKeyEvent." + extra.key);
};
```

