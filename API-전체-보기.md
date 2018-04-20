<h2>1. API 초기화 (Namespace: gigagenie)</h2>

|순번|서비스명|설명|비고|바로가기|
|:----:|:--------:|----------|:-----:|:-----:|
|1|API 초기화| GiGA Genie Service API 를 초기화 한다. | Web &rarr; Native | [gigagenie.init][4.1.1] |
|2|화자인식된 ContainerId로 변경|화자인식된 ContainerId로 App 실행 환경을 변경한다. | Web &rarr; Native | [gigagenie.init.changeContainerId][4.1.2]|
|3|Application Pause/Resume Event API|어플리케이션이 Pause 되거나 Resume 될 경우에 이벤트를 알려준다. |Native &rarr; Web | [gigagenie.init.onAppStatusChange][4.1.3] |
|4|단말 등록 정보 조회 |단말 등록 정보를 조회한다.|Web &rarr; Native | [gigagenie.init.getDeviceRegInfo][4.1.4] |
|5|Background Action<br>실행|Full/Overlay ActionCode에서 실행중인 웹에서 Background Action 을 실행한다.|Web &rarr; Native | [gigagenie.init.startBgAction][4.1.5] |
|6|Background Action<br>중지 |Full/Overlay ActionCode에서 실행중인 웹에서 실행중인 Background Action 을 중지한다.|Web &rarr; Native | [gigagenie.init.stopBgAction][4.1.6] |
|7|Background Action<br>확인 |Full/Overlay ActionCode에서 현재 실행중인 background action 을 조회한다.|Web &rarr; Native | [gigagenie.init.checkBgAction][4.1.7] |
|8|Foreground Action<br>실행 |Background 에서 실행중인 웹에서 Foreground action을 실행한다.|Web &rarr; Native | [gigagenie.init.startFgAction][4.1.8] |
|9|Foreground Action<br>중지 |Background 에서 실행중인 웹에서 Foreground action을 중지한다.|Web &rarr; Native | [gigagenie.init.stopFgAction][4.1.9] |
|10|Foreground Action<br>확인 |Background 에서 실행중인 웹에서 Foreground action을 조회한다.|Web &rarr; Native | [gigagenie.init.checkFgAction][4.1.10] |
|11|Foreground 함수 호출 |Background Action 에서 Foreground 에 등록된 gigagenie.init.onFgCall 함수를 호출한다.|Web &rarr; Native | [gigagenie.init.fgCall][4.1.11] |
|12|Foreground 호출 함수 등록 |11번에서 호출되기 위한 Foreground Action의 함수를 등록한다|Native &rarr; Web | [gigagenie.init.onFgCall][4.1.12] |
|13|Background 함수 호출|Foreground Action 에서 Background 에 등록된 gigagenie.init.onBgCall 함수를 호출한다.|Web &rarr; Native | [gigagenie.init.bgCall][4.1.13] |
|14|Background 호출 함수 등록 |13번에서 호출되기 위한 Foreground Action의 함수를 등록한다|Native &rarr; Web | [gigagenie.init.onBgCall][4.1.14] |
|15|다른 app 호출|다른 app 을 호출한다.|Web &rarr; Native | [gigagenie.init.runApp][4.1.15] |

<h2>2. Voice API 리스트 정보 (Namespace: gigagenie.voice)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>음성 인식 요청</td>
<td>사용자에게 안내를 하고 음성 인식 대기한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.getVoiceText][4.2.1]
</td>
</tr>
<tr>
<td>2</td>
<td>TTS 입력</td>
<td>입력 Text를 사용자에게 TTS로 전달한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.sendTTS][4.2.2]
</td>
</tr>
<tr>
<td>3</td>
<td>음성 명령 수신</td>
<td>이전페이지, 다음페이지 음성 명령 코드를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onVoiceCommand][4.2.3]
</td>
</tr>
<tr>
<td>4</td>
<td>음성 명령 수신 설정</td>
<td>KWS 이후 번호 선택과 확인/취소 등을 웹에 전달하도록 설정한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.setKwsVoiceRecv][4.2.4]
</td>
</tr>
<tr>
<td>5</td>
<td>음성 선택 번호 수신</td>
<td>사용자가 특정 번호를 발화하면 발화된 번호를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onSelectedIndex][4.2.5]
</td>
</tr>
<tr>
<td>6</td>
<td>서비스 종료 요청 수신</td>
<td>음성명령(종료), 리모컨 나가기 키 수신 시 서비스 종료 요청을 전달한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onRequestClose][4.2.6]
</td>
</tr>
<tr>
<td>7</td>
<td>서비스 종료처리 완료</td>
<td>서비스 종료 요청에 대한 내부 종료 처리가 완료되었음을 알린다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.svcFinished][4.2.7]
</td>
</tr>
<tr>
<td>8</td>
<td>Action 수신</td>
<td>대화에서 현재 실행중인 앱의 ActionCode (대화 SDK: Intent명) 수신시 해당 Action 을 전달한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onActionEvent][4.2.8]
</td>
</tr>
<tr>
<td>9</td>
<td>TTS 중단</td>
<td>TTS를 중단한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.stopTTS][4.2.9]
</td>
</tr>
<tr>
<td>10</td>
<td>음성 필터 설정</td>
<td>Keyword Spotting(예: 기가지니), 이후 발화 내용 중 App에서 Catch하고자 하는 단어를 설정한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.setVoiceFilter][4.2.10]
</td>
</tr>
<tr>
<td>11</td>
<td>음성 필터 삭제</td>
<td>음성 필터 설정을 제거한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.resetVoiceFilter][4.2.11]
</td>
</tr>
<tr>
<td>12</td>
<td>음성 필터 결과 수신</td>
<td>음성 필터에 설정한 단어가 발화 내용에 포함될 경우 콜백으로 전달한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onVoiceFilterMsg][4.2.12]
</td>
</tr>
<tr>
<td>13</td>
<td>화자식별 목소리 등록 수신</td>
<td>화자식별/인증 목소리 등록 결과를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onReqToneResults][4.2.13]
</td>
</tr>
<tr>
<td>14</td>
<td>음성인식 도메인 설정</td>
<td>음성인식 도메인을 설정한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.setVoiceRecogDomain][4.2.14]
</td>
</tr>
<tr>
<td>15</td>
<td>도메인설정 타임아웃 수신</td>
<td>도메인 설정 타임아웃 이벤트를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onVocDomainTimeout][4.2.15]
</td>
</tr>
<tr>
<td>16</td>
<td>스트리밍 음성인식 설정</td>
<td>스트리밍 음성인식모드를 설정한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.setStreamingRecognize][4.2.16]
</td>
</tr>
<tr>
<td>17</td>
<td>스트리밍 음성인식 결과 수신</td>
<td>2.16에서 설정된 mode에 따라 음성인식 결과를 전달한다.</td>
<td>Native &rarr; Web</td>
<td>

[voice.onStreamingRecognize][4.2.17]
</td>
</tr>
<tr>
<td>18</td>
<td>스트리밍 음성인식 모드 조회</td>
<td>스트리밍 음성인식모드 상태를 확인한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.checkStreamingRecognize][4.2.18]
</td>
</tr>
<tr>
<td>19</td>
<td>KWS 상태 변경</td>
<td>KWS 활성화 상태를 변경한다.</td>
<td>Web &rarr; Native</td>
<td>

[voice.setKwsStatus][4.2.19]
</td>
</tr>
</tbody>
</table>

<h2>3. 통화 API 리스트 정보 (Namespace: gigagenie.call)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>통화 요청</td>
<td>입력한 번호로 GiGA Genie 의 통화 서비스를 요청한다.</td>
<td>Web &rarr; Native</td>
<td>

[call.requestCall][4.3.1]
</td>
</tr>
</tbody>
</table>

<h2>4. 데이터 관리 (Namespace: gigagenie.appdata)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>데이터네임스페이스 생성 API</td>
<td>G-Box 의 특정 앱에 네임스페이스를 생성한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.createNameSpace][4.4.1]
</td>
</tr>
<tr>
<td>2</td>
<td>데이터네임스페이스 삭제 API</td>
<td>G-Box 의 특정 앱에 생성된 네임스페이스를 삭제한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.destroyNameSpace][4.4.2]
</td>
</tr>
<tr>
<td>3</td>
<td>데이터조회 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 데이터를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.getKeyData][4.4.3]
</td>
</tr>
<tr>
<td>4</td>
<td>데이터설정 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 데이터를 설정한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.setKeyData][4.4.4]
</td>
</tr>
<tr>
<td>5</td>
<td>데이터삭제 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 Key-Data 를 삭제한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.delKeyData][4.4.5]
</td>
</tr>
<tr>
<td>6</td>
<td>Key 찾기 API</td>
<td>G-Box 의 특정 앱/네임스페이스에서 text 로 Key 를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appdata.findKeys][4.4.6]
</td>
</tr>
</tbody>
</table>

<h2>5. G-Box 정보 관리 (Namespace: gigagenie.appinfo)</h2>   
※ 현재 대기/동작 모드 전환 API는 제공되지 않습니다.   <br>
  대신에 화면을 활용하려면 TTS API를 활용하여 TV를 키라는 안내 멘트는 제공 가능합니다.  <br><br>

<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>AppID 조회</td>
<td>G-Box 의 해당 App 에 대한 ID 를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getContainerId][4.5.1]
</td>
</tr>
<tr>
<td>2</td>
<td>AuthKey 조회</td>
<td>G-Box 의 해당 App 에 설정된 AuthKey 를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getAuthKey][4.5.2]
</td>
</tr>
<tr>
<td>3</td>
<td>AuthKey 설정</td>
<td>G-Box 의 해당 App 의 AuthKey 를 설정한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.setAuthKey][4.5.3]
</td>
</tr>
<tr>
<td>4</td>
<td>AuthKey 삭제</td>
<td>G-Box 의 해당 App 의 AuthKey 를 삭제한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.delAuthKey][4.5.4]
</td>
</tr>
<tr>
<td>5</td>
<td>Push 보내기</td>
<td>Companion App 또는 다른 G-Box 에 Push 메시지를 보낸다.</td>
<td>Web &rarr; Native &rarr; Mobile App</td>
<td>

[appinfo.sendPushMsg][4.5.5]
</td>
</tr>
<tr>
<td>6</td>
<td>Screen 제한 조회 API</td>
<td>Screen 이용이 제한되는지 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getScreenLimit][4.5.6]
</td>
</tr>

<tr>
<td>7</td>
<td>우리집 주소 조회</td>
<td>Companion App 에서 설정한 우리집 주소를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getAddress][4.5.7]
</td>
</tr>
<tr>
<td>8</td>
<td>User 정보 조회</td>
<td>ContainerID에 대한 User 정보를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getUserInfo][4.5.8]
</td>
</tr>
<tr>
<td>9</td>
<td>User 설정 정보 조회</td>
<td>사용자가 설정한 정보를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getUserSetInfo][4.5.9]
</td>
</tr>
<tr>
<td>10</td>
<td>주소록 조회</td>
<td>간편송금등을 위한 주소록을 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[appinfo.queryAddressBook][4.5.10]
</td>
</tr>
<tr>
<td>11</td>
<td>상세주소 조회</td>
<td>Companion App 에서 설정한 우리집 상세 주소를 조회한다. </td>
<td>Web &rarr; Native</td>
<td>

[appinfo.getAddressDetail][4.5.11]
</td>
</tr>
<tr>
<td>12</td>
<td>계정변경Event 수신</td>
<td>계정변경 이벤트를 수신한다. </td>
<td>Native &rarr; Web</td>
<td>

[appinfo.onChangeUser][4.5.12]
</td>
</tr>
</tbody>
</table>

<h2>6. Media API  (Namespace: gigagenie.media)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<tr>
<td>1</td>
<td>Mute 이벤트</td>
<td>Mute/unMute 해제 이벤트 전달 

**(Mandatory)**
</td>
<td>Native &rarr; Web</td>
<td>

[media.onMuteRequest][4.6.1]
</td>
</tr>
<tr>
<td>2</td>
<td>소프트키보드 표시</td>
<td>화면에 소프트 키보드를 표시한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.showSoftKeyboard][4.6.2]
</td>
</tr>
<tr>
<td>3</td>
<td>리모콘키 이벤트 수신</td>
<td>리모콘키 이벤트를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[media.onRemoteKeyEvent][4.6.3]
</td>
</tr>
<tr>
<td>4</td>
<td>음성 녹음 API</td>
<td>음성 녹음 및 녹음 데이터를 전달한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.startRecordAudio][4.6.4]
</td>
</tr>
<tr>
<td>5</td>
<td>음성 녹음 수신</td>
<td>음성 녹음 API 에 의한 녹음 결과를 받는 Event Callback이다.</td>
<td>Native &rarr; Web</td>
<td>

[media.onVoiceRecordComplete][4.6.5]
</td>
</tr>
<tr>
<td>6</td>
<td>음성 녹음 중지</td>
<td>음성 녹음을 중지한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.stopRecordAudio][4.6.6]
</td>
</tr>
<tr>
<td>7</td>
<td>Channel 생성</td>
<td>기가지니와 P2P로 데이터를 전송하기 위한 Channel을 생성한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.createChannel][4.6.7]
</td>
</tr>
<tr>
<td>8</td>
<td>Channel 제거</td>
<td>생성한 Channel을 제거한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.destroyChannel][4.6.8]
</td>
</tr>
<tr>
<td>9</td>
<td>WebRTC Audio 연결</td>
<td>생성한 channel에WebRTC 프로토콜 기반 Audio Stream 을 연결한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.startWebRTCAudio][4.6.9]
</td>
</tr>
<tr>
<td>10</td>
<td>WebRTC Audio 연결 해제</td>
<td>생성한 webrtcaudio 연결을 해제한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.stopWebRTCAudio][4.6.10]
</td>
</tr>
<tr>
<td>11</td>
<td>Channel 연결 유지</td>
<td>생성한 Channel 연결을 유지한다.</td>
<td>Web &rarr; Native</td>
<td>

[media.keepaliveChannel][4.6.11]
</td>
</tr>
<tr>
<td>12</td>
<td>Channel 이벤트 수신</td>
<td>생성한 Channel의 이벤트를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[media.onChannelEvent][4.6.12]
</td>
</tr>
</tbody>
</table>

<h2>7. Payment API  (Namespace: gigagenie.payment)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>OTV 사용자 확인</td>
<td>OTV 결제를 위한 사용자 인증 및 상태 체크를 요청한다.</td>
<td>Web &rarr; Native</td>
<td>

[payment.otvCheckUser][4.7.1]
</td>
</tr>
<tr>
<td>2</td>
<td>OTV 결제 토큰 요청</td>
<td>OTV 결제 토큰을 요청한다.</td>
<td>Web &rarr; Native</td>
<td>

[payment.otvReqPayToken][4.7.2]
</td>
</tr>
<tr>
<td>3</td>
<td>OTV 결제 인증-결제 토큰 요청</td>
<td>OTV 결제를 위한 인증-결제 토큰을 요청한다.</td>
<td>Web &rarr; Native</td>
<td>

[payment.otvReqPayTokenWithAuth][4.7.3]
</td>
</tr>
</tbody>
</table>

<h2>8. 영상인식API (Namespace: gigagenie.vision)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>영상인식 서비스 시작</td>
<td>영상인식 서비스를 시작한다</td>
<td>Web &rarr; Native</td>
<td>

[vision.stopFaceAnalysis][4.8.1]
</td>
</tr>
<tr>
<td>2</td>
<td>영상인식 서비스 중지</td>
<td>영상인식 서비스를 중지한다.</td>
<td>Web &rarr; Native</td>
<td>

[vision.startFaceAnalysis][4.8.2]
</td>
</tr>
<tr>
<td>3</td>
<td>영상인식 정보 수신</td>
<td>영상인식 정보를 수신한다.</td>
<td>Native &rarr; Web</td>
<td>

[vision.onFaceAnalysisResult][4.8.3]
</td>
</tr>
</tbody>
</table>

<h2>9. 통계 API (Namespace: gigagenie.stat)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Event Tracking API</td>
<td>Tracking 하고자 하는 Event를 설정한다. </td>
<td>Web &rarr; Native</td>
<td>

[stat.trackEvent][4.9.1]
</td>
</tr>
</tbody>
</table>

<h2>10. Admin API (Namespace: gigagenie.admin)</h2>
<table>
<thead>
<tr>
<th>순번</th>
<th>서비스명</th>
<th>설명</th>
<th>비고</th>
<th>바로가기</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>앱 인증정보 조회</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다. </td>
<td>Web &rarr; Native</td>
<td>

[admin.getAuthAppList][4.10.1]
</td>
</tr>
<tr>
<td>2</td>
<td>앱AuthKey 정보 삭제</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다. </td>
<td>Web &rarr; Native</td>
<td>

[admin.delAuthKey][4.10.2]
</td>
</tr>
<tr>
<td>3</td>
<td>앱설정 데이터 삭제</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[admin.delAppData][4.10.3]
</td>
</tr>
<tr>
<td>4</td>
<td>앱 설정 정보 조회</td>
<td>특정 앱의 상세 정보(인증, 데이터유무)를 조회한다.</td>
<td>Web &rarr; Native</td>
<td>

[admin.getAppSetFlag][4.10.4]
</td>
</tr>
</tbody>
</table>

[4.1.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init
[4.1.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.changeContainerId
[4.1.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.onAppStatusChange
[4.1.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.getDeviceRegInfo
[4.1.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.startBgAction
[4.1.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.stopBgAction
[4.1.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.checkBgAction
[4.1.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.startFgAction
[4.1.9]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.stopFgAction
[4.1.10]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.checkFgAction
[4.1.11]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.fgCall
[4.1.12]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.onFgCall
[4.1.13]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.bgCall
[4.1.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.onBgCall
[4.1.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/init.runApp

[4.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.2-Voice-API
[4.2.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.getVoiceText
[4.2.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.sendTTS
[4.2.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVoiceCommand
[4.2.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setKwsVoiceRecv
[4.2.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onSelectedIndex
[4.2.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onRequestClose
[4.2.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.svcFinished
[4.2.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onActionEvent
[4.2.9]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.stopTTS
[4.2.10]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setVoiceFilter
[4.2.11]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.resetVoiceFilter
[4.2.12]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVoiceFilterMsg
[4.2.13]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onReqToneResults
[4.2.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setVoiceRecogDomain
[4.2.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVocDomainTimeout
[4.2.16]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setStreamingRecognize
[4.2.17]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onStreamingRecogResult
[4.2.18]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.checkStreamingRecognize
[4.2.19]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setKwsStatus

[4.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.3-Call-API
[4.3.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/call.requestCall

[4.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.4-%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B4%80%EB%A6%AC-API
[4.4.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.createNameSpace
[4.4.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.destroyNameSpace
[4.4.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.getKeyData
[4.4.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.setKeyData
[4.4.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.delKeyData
[4.4.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appdata.findKeys

[4.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.5-G-Box-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A6%AC-API
[4.5.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getContainerId
[4.5.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getAuthKey
[4.5.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.setAuthKey
[4.5.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.delAuthKey
[4.5.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.sendPushMsg
[4.5.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getScreenLimit
[4.5.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getAddress
[4.5.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getUserInfo
[4.5.9]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getUserSetInfo
[4.5.10]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.queryAddressBook
[4.5.11]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.getAddressDetail
[4.5.12]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.onChangeUser
[4.5.13]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.showRegistUI
[4.5.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/appinfo.clearRegistUI


[4.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.6-Media-API
[4.6.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onMuteRequest
[4.6.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.showSoftKeyboard
[4.6.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onRemoteKeyEvent
[4.6.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.startRecordAudio
[4.6.5]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onVoiceRecordComplete
[4.6.6]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.stopRecordAudio
[4.6.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.createChannel
[4.6.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.destroyChannel
[4.6.9]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.startWebRTCAudio
[4.6.10]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.stopWebRTCAudio
[4.6.11]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.keepaliveChannel
[4.6.12]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onChannelEvent
[4.6.13]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.getOTVChannel
[4.6.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.setOTVChannel
[4.6.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.sendMsgToOTVWebApp
[4.6.16]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onOTVWebAppMsg

[4.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.7-Payment-API
[4.7.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvCheckUser
[4.7.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvReqPayToken
[4.7.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvReqPayTokenWithAuth
[4.7.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.getOtvSaid

[4.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.8-Vision-API
[4.8.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.startFaceAnalysis
[4.8.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.stopFaceAnalysis
[4.8.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.onFaceAnalysisResult


[4.9.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/stat.trackEvent

[4.10.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.getAuthAppList
[4.10.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.delAuthKey
[4.10.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.delAppData
[4.10.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.getAppSetFlag