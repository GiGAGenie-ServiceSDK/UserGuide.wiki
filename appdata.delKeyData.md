# gigagenie.appdata.delKeyData

## API 설명

- **데이터 삭제 API**
- 특정 이름의 데이터네임스페이스에 Key와 Data를 삭제함

<br>

## API 구조

- function delKeyData(options,callback)
- `options`
  - `namespace`: (String, Mandatory) 삭제하려는 key의 appdata Namespace
  - `key`: (String, Mandatory) 해당 NameSpace 에서 삭제하고자 하는 Key
- `result_cd`
  - `200`: 성공
  - `403`: 해당 NameSpace 가 존재하지 않음
  - `404`: 해당 Key 가 존재하지 않음
  - `500`: 시스템 Error
- `extra`
  - null

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.namespace = 'userappprofile';
options.key = 'appusername';
gigagenie.appdata.delKeyData(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log(options.key + ":" + extra.data + " is deleted");
    } else {
        console.log("Error");
    }
});
// promise 방식
var options = {};
options.namespace = 'userappprofile';
options.key = 'appusername';
gigagenie.appdata.delKeyData(options).then(function (extra) {
    console.log(options.key + ":" + extra.data + " is deleted");
}).catch(function (result_cd, result_msg, extra) {
    console.log("Error");
})
```

