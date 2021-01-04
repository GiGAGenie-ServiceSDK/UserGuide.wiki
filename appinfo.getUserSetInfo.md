# gigagenie.appinfo.getUserSetInfo

## API 설명

- **User 설정 정보 조회 API**
- User가 설정한 정보를 조회함
- 이 정보는 Companion App 에서 기가지니 사용자의 주문 등을 위해서 입력한 정보(이름, 전화번호, 상세 주소값)임
- containerid 전환에 영향을 받지 않음

<br>

## API 구조

- function getUserSetInfo(options,callback)
- `options`
  - null
- `result_cd`
  - `200`: 성공
  - `500`: 시스템 Error
- `extra` (사용자가 설정한 값이 없을 경우 null 전달)
  - `address`: (String) 사용자 주소(동단위)
  - `subaddress`: (String) 상세 주소
  - `gpsX`: (String) WGS84 경도 좌표
  - `gpsY`: (String) WGS84 위도 좌표
  - `posX`: (String) GRS80(UTM-K) 경도 좌표
  - `posY`: (String) GRS80(UTM-K) 위도 좌표

<br>

## 사용 예시

```javascript
gigagenie.appinfo.getUserSetInfo(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        var address = extra.address;
        console.log("address:" + address);
    } else {
        console.log("getUserInfo fail.");
    }
});
```