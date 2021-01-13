# gigagenie.payment.otvCheckUser

## API 설명

- **OTV 결제 사용자 확인 API**
- OTV 결제를 위한 사용자 인증 및 상태체크를 요청함
- 결제 이용 가능 사용자가 아닌 경우 가입을 제안함

<br>

## API 구조

- function otvCheckUser(options,callback)
- `options`
  - `homeShoppingCode`: (String, Mandatory) 제휴사 코드
  - `payOption`: (Number, Mandatory) 인증 방법으로 다음 두 가지를 지원함
    - `1`: 리모콘
    - `2`: 음성
- `result_cd`
  - `200`: 성공
  - `410 `: 요청 중 신규 요청으로 중지됨
  - `500`: 시스템 Error
- `extra`
  - `authResult`: (String) 인증 결과

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.homeShoppingCode = "1111111111";
options.payOption = 2;
gigagenie.payment.otvCheckUser(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        if (extra.authResult == "Success") {
            console.log("User Can Pay..");
        }
    } else {
        console.log("setAudioRecog Fail");
    }
});
```