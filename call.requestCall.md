# gigagenie.call.requestCall

## API 설명

- **통화 요청 API**
- 입력한 번호로 GiGA Genie 통화 서비스를 요청함

<br>

## API 구조

- function requestCall(options,callback)
- `options`
  - `callnumber`: (String, Mandatory) 통화를 요청할 전화번호
  - `calltype`: (Int, Mandatory) 통화 타입
    - `0`: 음성 통화
    - `1`: 영상 통화
- `result_cd`
  - `200`: 성공
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback
var options = {};
options.callnumber = "021234567";
options.calltype = 0;
gigagenie.call.requestCall(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Received Call Number is " + extra.callnumber);
    };
});

// promise
var options = {};
options.callnumber = "021234567";
options.calltype = 0;
gigagenie.call.requestCall(options).then(function (extra) {
    console.log("Received Call Number is " + extra.callnumber);
}).catch(function (result_cd, result_msg, extra) {
    // 
})
```