## WebRTC Audio 연결하기

### 용어 정리
  * 기가지니 클라이언트 : 기가지니 서비스SDK를 이용하여 기가지니 단말에서 사용하는 클라이언트
  * 외부 클라이언트 : 기가지니와 연결하기 위해 사용하는 외부에서 사용하는 클라이언트

### 전체 이용 플로우 
  * (기가지니) CreateChannel -> (외부) Join session -> (기가지니) StartWebRTCAudio -> (기가지니 또는 외부) StopWebRTCAudio -> (기가지니 또는 외부) destroyChannel 순으로 진행됩니다.

  * ![image](https://user-images.githubusercontent.com/32326946/31703620-6598aa7e-b418-11e7-81b9-4d1b9e91f2a8.png)

### 세부 이용 플로우
1. 기가지니 클라이언트에서 Channel을 생성합니다.  
[CreateChannel] 를 이용하여 데이터를 전송하기 위한 Channel을 생성합니다. 

    * WebRTC 연결을 60초 이상 유지하고 싶을 때는 [keepaliveChannel] 을 이용합니다.

2. 외부 클라이언트에서 1에서 생성한 Channel로 Join을 요청합니다. : Join Session

3. 기가지니 클라이언트에서 [StartWebRTCAudio]를 이용하여 WebRTC Offer를 전송하고 WebRTC 연결을 시도합니다.  
※ 외부 클라이언트에서 Offer 전송은 불가합니다.

4. 외부 클라이언트에서 WebRTC Offer를 받고 [Send data]로 Answer를 전송합니다. 

5. 기가지니 클라이언트에서 WebRTC를 종료하고 싶을 때 [stopWebRTCAudio]를 이용합니다.  
외부 클라이언트는 새로고침하면 종료되며 종료 시 ICE 상태가 DISCONNECTED -> CLOSED 로 변경됩니다.

6. 사용한 Channel을 삭제하려면 기가지니 클라이언트에서 [destroyChannel]를 이용합니다.  
외부 클라이언트는 [destroy session]을 이용합니다.

[CreateChannel]:https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel
[keepaliveChannel]:https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.keepaliveChannel
[StartWebRTCAudio]:https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.startWebRTCAudio
[stopWebRTCAudio]:https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.stopWebRTCAudio
[destroyChannel]:https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.destroyChannel