# gigagenie.voice.onVoiceCommand

## API 설명

- **음성 명령 수신 API**
- 다음 페이지, 이전 페이지 등의 음성 명령 코드를 수신

<br>

## API 구조

- function callback(event,extra)
- `event` 는 다음의 음성 명령에 대해서 String으로 전달함
  - `nextPage`: 다음 페이지
  - `prevPage`: 이전 페이지
  - `naviNext`: 다음으로
  - `naviPrev`: 이전으로
- 확인, 취소는 `getVoiceText` 의 `mode=2` 에 대한 응답을 전달함
  - `confirm`: 확인
  - `cancel`: 취소

<br>

## 사용 예시

```javascript
gigagenie.voice.onVoiceCommand = function (event) {
    switch (event) {
        case 'nextPage':
            //navigate next page
            break;
        case 'prevPage':
            //navigate prev page
            break;
        default:
            break;
    }
};
```