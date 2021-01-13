# gigagenie.admin.getAppSetFlag

## API 설명

- **앱 설정 정보 조회 API**
- ktadmin 권한을 가진 AppID만 호출 가능한 API
- 특정 앱의 상세 정보(인증, 데이터유무)를 조회

<br>

## API 구조

- function getDetailInfo(options,callback)
- `options`
  - `appid`: (String, Mandatory) 조회하려는 appId
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra`
  - `authkeyflag`: (Boolean) AuthKey 설정 여부
    - `true`: 설정
    - `false`: 미설정
  - `dataflag`: (Boolean) 해당 appid의 데이터 저장 여부
    - `true`: 저장
    - `false`: 미저장

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.appid = "X0000000";
gigagenie.admin.getAppSetFlag(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        if (extra.authkeyflag) console.log("AuthKey exists");
        if (extra.authkeyflag) console.log("App Data exist");
    } else {
        console.log("getAppSetFlag Fail");
    }
});
```

