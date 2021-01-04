# gigagenie.appinfo.onChangeUser

## API 설명

- **계정변경 Event 수신 API**
- 계정변경 이벤트를 수신함
- 3rd Party App 이 실행 중일 때, 발화로 계정을 변경할 경우 이벤트가 전달됨
- `init.changeContainerId` 실행시에 본 이벤트는 발생하지 않음

<br>

## API 구조

- function callback(extra)
- extra
  - `changedContainerId`: (String, Mandatory) 변경된 계정의 ContainerId
  - `eventType`: (String, Mandatory) 계정 변경 유형으로 다음 두 가지 값을 가질 수 있음
    - 1: 계정 변경
    - 0: 계정 등록 해제(페어링 해제의 경우 등록되는 사용자가 없으며, ContainerId는 Mac-Id 기반으로 생성됨)

<br>

## 사용 예시

```javascript
// callback 방식
gigagenie.appinfo.onChangeUser(function (extra) {
    console.log('Changed User:' + extra.changedContainerId);
});
```

