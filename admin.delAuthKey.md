# gigagenie.admin.delAuthKey

## API 설명

- **앱 AuthKey 정보 삭제 API**
- ktadmin 권한을 가진 AppID만 호출 가능한 API
- 입력된 AppID의 AuthKey 정보를 삭제

<br>

## API 구조

- function delAuthKey(options,callback)
- `options`
  - `appid`: (String, Mandatory) AuthKey를 삭제하고자 하는 appId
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
gigagenie.admin.delAuthKey(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("delAuthKey Success");
    } else {
        console.log("delAuthKey Fail");
    }
});
```

