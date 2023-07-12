# gigagenie.voice.onRegToneResults

## API 설명

- **화자 식별 목소리 등록 이벤트 수신 API**
- 화자 인식(식별/인증) 목소리 등록 요청 Push 를 보내고 해당 결과를 수신하는 콜백

<br>

## API 구조

- function callback(extra)
  - `regResult`: (String, Mandatory) 등록 이벤트이며 다음의 값을 가짐
    - `01`: (화자식별) 목소리 등록 모드
    - `03`: (화자식별) 목소리 종료 모드
    - `04`: (화자식별) 목소리 취소 모드
    - `11`: (화자인증) 목소리 등록 모드
    - `13`: (화자인증) 목소리 종료 모드
    - `14`: (화자인증) 목소리 취소 모드

<br>

## 사용 예시

```javascript
// callback
gigagenie.voice.onRegToneResults = function (extra) {
    if (extra.reqEvent === "01") {
        // 적절한 Code 작성 필요
    } else if (extra.reqEvent === "03") {
        // 적절한 Code 작성 필요
    } else {
        // 적절한 Code 작성 필요
    }
};
```