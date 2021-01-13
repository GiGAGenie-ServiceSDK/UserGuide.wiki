# gigagenie.vision.stopFaceAnalysis

## API 설명

- **영상인식 서비스 중지 API**
- Camera 가 부착된 GiGA Genie에서 영상인식 서비스를 중지함

<br>

## API 구조

- function stopFaceAnalysis(options,callback)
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
// callback
gigagenie.vision.stopFaceAnalysis(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("stopFaceAnalysis Success");
    } else {
        console.log("stopFaceAnalysis Fail");
    }
});
```