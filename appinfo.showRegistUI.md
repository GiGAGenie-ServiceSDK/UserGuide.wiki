# gigagenie.appinfo.showRegistUI

## API 설명

- **계정 등록을 위한 모바일 QR 코드 출력 API**
- 계정 등록을 위한 모바일 QR 코드를 화면에 출력함
- 스마트폰에서 QR코드를 스캔하면 기가지니 앱이 설치되어 있지 않은 경우 앱스토어(또는 플레이스토어)로 이동하거나 기가지니 앱이 설치되어 있는 경우 앱을 실행시키는 웹링크를 QR코드로 보여줌
- **해상도에 따라 `showRegistUI` 와 `showRegistUIHD` 중 선택하여 사용할 수 있음**

<br>

## API 구조

- function showRegistUI(), function showRegistUIHD()
- `options`
  - null

<br>

## 사용 예시

```javascript
gigagenie.appinfo.showRegistUI();
gigagenie.appinfo.showRegistUIHD();
```

