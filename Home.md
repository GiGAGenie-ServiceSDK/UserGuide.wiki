# GiGA Genie Service SDK User Guide

**<h2>기가지니 서비스SDK 이용가이드 및 예제를 확인하실 수 있습니다.</h2>**

* [개요][1. 개요]
* [일반사항][2. 일반사항]
* [참고사항][5. 참고사항]
* [통합개발환경][8. 통합개발환경]
* [Appendix][6. 별첨]
* [API 전체 보기][3. Namespace별 서비스 제공 목록]
* [기가지니 웹앱 로그 관리 가이드](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/7.%EA%B8%B0%EA%B0%80%EC%A7%80%EB%8B%88-%EC%9B%B9%EC%95%B1-%EB%A1%9C%EA%B7%B8-%EA%B4%80%EB%A6%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)
* [예제(Sample Code Open Sources)](https://github.com/GiGAGenie-ServiceSDK)  

### **※ 먼저 [시작하기 전에 알아야 할 것들](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-%EC%A0%84%EC%97%90-%EC%95%8C%EC%95%84%EC%95%BC-%ED%95%A0-%EA%B2%83%EB%93%A4)을 확인해 주세요! ※**  

[What's New?]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/What's-New%3F
[1. 개요]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EA%B0%9C%EC%9A%94
[2. 일반사항]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%9D%BC%EB%B0%98%EC%82%AC%ED%95%AD
[3. Namespace별 서비스 제공 목록]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/API-%EC%A0%84%EC%B2%B4-%EB%B3%B4%EA%B8%B0
[4. API설명]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.-API-%EC%84%A4%EB%AA%85
[5. 참고사항]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%B0%B8%EA%B3%A0%EC%82%AC%ED%95%AD
[6. 별첨]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix
[7. PDF 이용가이드]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/blob/master/GiGA%20Genie%20Service%20SDK%20Guide_v1.4.pdf
[8. 통합개발환경]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%ED%86%B5%ED%95%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD

**<h2>개발자모드 설정 방법</h2>**

※ 개발자 모드는 BaseURLTB 로 연결됩니다. (개발자 모드를 해제하면 BaseURL 로 연결됩니다.)

**<h4>[기가지니 1/2의 경우]</h4>**

1. [GiGA Genie Developers](https://apilink.kt.co.kr/)에서 AppID를 발급 받으세요.

2. 기가지니 단말에서 "개발자모드"로 발화하여 개발자모드를 실행하세요.

    * 예시) "기가지니, 개발자모드"

3. 개발자모드가 실행되면 AppID 입력 창이 보입니다. 리모컨으로 입력하세요.

    ![developermode_main](https://user-images.githubusercontent.com/32326946/30946582-e7a0f550-a43f-11e7-9321-5cdd7d175b17.png)


    ① 위/아래 방향키로 K, E, T를 선택할 수 있습니다.

    ② 숫자키로 7자리 숫자를 입력합니다. 잘못 입력할 경우 좌측 방향키로 수정할 수 있습니다.

    ③ '계속'을 눌러 개발자모드 인증을 시작합니다.

4. 화면에 보이는 인증코드를 3분 안에 개발자센터에 입력하세요.

    ![developermode_auth](https://user-images.githubusercontent.com/32326946/30946622-148e1b88-a440-11e7-80ea-1da26f56bdb9.png)

5. 인증 되었습니다! 개발 중인 페이지 주소를 입력하여 이용하세요.

    ![developermode_page](https://user-images.githubusercontent.com/32326946/30946655-3c9061f4-a440-11e7-9d6c-88a70a909f3e.png)

6. 개발자 모드를 해제하고 싶다면? 발화로 "개발자모드 해제" 하거나 개발자모드 해제 버튼을 누르면 됩니다.
    * 예시) "기가지니, 개발자모드 해제"

    ![developermode_release](https://user-images.githubusercontent.com/32326946/30959727-fe2b348e-a47b-11e7-8bb7-d85fe1233a50.png)

**<h4>[기가지니 LTE의 경우]</h4>**
1. [GiGA Genie Developers](https://apilink.kt.co.kr/)에서 AppID를 발급 받으세요.

2. 기가지니 단말에서 "개발자모드"로 발화하여 개발자모드를 실행하세요.

   * 예시) "기가지니, 개발자모드"

3. 기가지니 LTE와 페어링 된 휴대 단말로 기가지니 푸시가 전송됩니다.

4. 푸시 메시지를 선택하면 개발자모드 실행을 위한 AppID 입력창이 보입니다. 발급받은 AppID를 입력하세요.

   <img src="https://user-images.githubusercontent.com/32185875/51165694-779e8b80-18e4-11e9-8a9c-0489fb90f11e.png" width="400" height="510">

   ① 드롭다운 박스를 펼쳐 K, E, T를 선택할 수 있습니다.

   ② 7자리 숫자를 입력합니다.

   ③ '인증코드 발급' 버튼을 눌러 개발자 모드 인증을 시작합니다.

5. 화면에 보이는 인증코드를 3분 안에 개발자센터에 입력하세요.

   <img src="https://user-images.githubusercontent.com/32185875/51165699-7bcaa900-18e4-11e9-9639-efe399019189.png" width="350" height="500">

6. 인증 되었습니다. 이제 [통합개발환경][8. 통합개발환경] 페이지로 이동하여 웹 환경에서 쉽게 디버깅 해보세요.

7. 개발자 모드를 해제하고 싶다면? 발화로 “개발자모드 해제”를 하면 됩니다.
   * 예시) "기가지니, 개발자모드 해제"