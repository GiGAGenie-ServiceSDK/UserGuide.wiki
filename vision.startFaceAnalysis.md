# gigagenie.vision.startFaceAnalysis

## API 설명

- **영상인식 서비스 시작 API**
- Camera 가 부착된 GiGA Genie에서 영상인식 서비스를 시작함
- 영상인식 서비스가 시작되면 `vision.onFaceAnalysisResult` 에 영상인식정보 Event가 올라옴

<br>

## API 구조

- function startFaceAnalysis(options,callback)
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
gigagenie.vision.startFaceAnalysis(null, function (result_cd, result_msg, extra) {
    if (result_cd === 200) {
        console.log("startFaceAnalysis Success");
    } else {
        console.log("startFaceAnalysis Fail");
    }
});
```