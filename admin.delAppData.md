# gigagenie.admin.delAppData

## API 설명

- **앱 설정 데이터 삭제 API**
- ktadmin 권한을 가진 AppID만 호출 가능한 API
- AuthKey가 설정된 앱 리스트를 조회

<br>

## API 구조

- `function delAppData(options, callback)`
- `options`
  - `appid`: (String, Mandatory) 조회하려는 appId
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
options.appid = "X0000000";
gigagenie.admin.delAppData(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("delAppData Success");
    } else {
        console.log("delAppData Fail");
    }
});
```

