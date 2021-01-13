# gigagenie.admin.getAuthAppList

## API 설명

- **앱 인증 정보 조회 API**
- ktadmin 권한을 가진 AppID만 호출 가능한 API
- AuthKey가 설정된 앱 리스트를 조회

<br>

## API 구조

- function getAuthAppList(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra`
  - `appidlist`: (StringArray) AuthKey 가 설정된 appid 리스트

<br>

## 사용 예시

```javascript
// callback 방식
gigagenie.admin.getAuthAppList(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        var appidlist = extra.appidlist;
        for (var i = 0; i < appidlist.length; i++) console.log(appidlist[i]);
    } else {
        console.log("getAppSetFlag Fail");
    }
});
```

