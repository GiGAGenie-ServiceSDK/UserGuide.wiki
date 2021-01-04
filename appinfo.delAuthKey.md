# gigagenie.appinfo.delAuthKey

## API 설명

- **AuthKey 삭제 API**
- 해당 앱에 대한 G-Box의 AuthKey를 삭제함

<br>

## API 구조

- function delAuthKey(options,callback)
- `options`
  - null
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
gigagenie.appinfo.delAuthKey(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("AuthKey Deleting is Success");
    } else {
        console.log("AuthKey Deleting is fail.");
    }
});
// promise 방식
var options = {};
gigagenie.appinfo.setAuthKey(options).then(function (extra) {
    console.log("AuthKey Deleting is Success");
}).catch(function (result_cd, result_msg, extra) {
    console.log("AuthKey Deleting is fail.");
})
```

