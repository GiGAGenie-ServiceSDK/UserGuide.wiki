# gigagenie.appinfo.queryAddressBook

## API 설명

- **주소록 조회 API**
- 간편송금 주소록을 이름이나 번호로 조회함

<br>

## API 구조

- function queryAddressBook(options,callback)
- `options`
  - `queryby`: (Mandatory, String) 다음 두 가지 값을 가질 수 있음
    - `byname`: 이름으로 조회
    - `list`: 등록된 모든 번호 조회
  - `name`: (Optional, String) 별칭 또는 실명이며 매치되는 것을 전달함
- `result_cd`
  - `200`: 성공
  - `404`: 조회된 연락처 없음
  - `500`: 시스템 Error
- `extra`
  - `addresscnt`: (Int) 조회된 address 수
  - `address`: (JSONArray) 조회된 address 리스트
    - `nickname`: (String) 별칭
    - `name`: (String) 실명
    - `telno`: (String) 모바일 번호

<br>

## 사용 예시

```javascript
// callback 방식
var options = {};
options.queryby = "bytelno"
gigagenie.appinfo.queryAddressBook(options, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("Address is:" + JSON.stringify(extra.address));
    } else {
        console.log("queryAddressBook fail.");
    }
});
```

