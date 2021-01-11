# gigagenie.media.onMuteRequest

## API 설명

- **Mute 이벤트 API**
- G-Box 의 복합 상황에서 ContainerApp에 Mute 요청 이벤트 수신하는 콜백
- G-Box 복합 상황은 ContainerApp 에서 준수해야 되는 사항으로 HTML에서 동영상, 오디오 플레이시에 onMuteRequest 이벤트를 수신하여 동영상, 오디오의 음성을 Off 해야만 함 **(강제 사항으로, App 차단 가능함)**

<br>

## API 구조

- function callback(extra)
- `extra`
  - `mute`: (Boolean, Mandatory) 오디오 On/Off에 대한 값
    - `true`: mute 상태(오디오를 Off해야 함)
    - `false`: mute 상태 해제(오디오 On)

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
gigagenie.media.onMuteRequest = function (extra) {
    if (extra.mute) {
        console.log("mute requested ");
        //동영상, 오디오 Mute
    } else {
        console.log("mute is released ");
        //동영상, 오디오 Mute 해제
    };
};
```

활용 예제는 [(GiGA Genie 구구단)](https://github.com/GiGAGenie-ServiceSDK/gigagenie-ninenine)에서 확인 가능합니다