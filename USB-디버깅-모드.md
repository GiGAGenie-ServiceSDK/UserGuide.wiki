# USB 디버깅 모드

## 상용 Firmware 개발자 모드 설정 방법

## Firmware 확인

**시스템 설정 > 시스템 정보** (상용버전 : 1.X.XXXX, 개발자버전 : 15.X.XXXX)

![n-1](n-1.png)

## USB 디버깅 활성화

![n-2](n-2.png)

## USB 디버깅 모드 안될 때

**Enable usb device mode 활성 후 재부팅**

## Enable usb device mode : Enable 설정 (Off → On)

![n-3](n-3.png)

### 다시 시작

![n-4](n-4.png)

## 연결 상태 unauthorized 해결 방법

**USB 디버깅 On → Off**

```bash
% adb devices
List of devices attached
M4210902V04S296K	unauthorized
```

```bash
% adb devices
List of devices attached
M4210902V04S296K	device
```