# gigagenie.appinfo.getAddress

## API 설명

- **우리집 주소 조회 API**
- GiGA Genie 에 설정된 우리집 주소를 조회함
- 우리집 주소는 Companion App 에서 설정한 주소 정보임

<br>

## API 구조

- function getAddress(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 성공
  - `404`: 저장된 주소값 없음
  - `500`: 시스템 Error
- `extra`
  - `address`: (String) 우리집 주소로 설정된 주소

<br>

## 사용 예시

```javascript
//callback 방식
gigagenie.appinfo.getAddress(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        var address = extra.address;
        console.log("GiGA Genie Home Address=" + address + " " + subaddress);
    } else if (result_cd === 404) {
        var address = extra.address;
        console.log("Address is not found");
    } else {
        console.log("Getting Home Address fail.");
    }
});
```

