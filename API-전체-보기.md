<h2>1. API 초기화 (Namespace: gigagenie)</h2>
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
<td>API 초기화</td>
<td>GiGA Genie Service API 를 초기화 한다.</td>
<td>Web &rarr; Native</td>
</tr>
</tbody>
</table>
<h2>2. Voice API 리스트 정보 (Namespace: gigagenie.voice)</h2>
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
<td>음성 인식 요청</td>
<td>사용자에게 안내를 하고 음성 인식 대기한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>2</td>
<td>TTS 입력</td>
<td>입력 Text를 사용자에게 TTS로 전달한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>음성 명령 수신</td>
<td>이전페이지, 다음페이지 음성 명령 코드를 수신한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>4</td>
<td>음성 명령 수신 설정</td>
<td>KWS 이후 번호 선택과 확인/취소 등을 웹에 전달하도록 설정한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>5</td>
<td>음성 선택 번호 수신</td>
<td>사용자가 특정 번호를 발화하면 발화된 번호를 수신한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>6</td>
<td>서비스 종료 요청 수신</td>
<td>음성명령(종료), 리모컨 나가기 키 수신 시 서비스 종료 요청을 전달한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>7</td>
<td>서비스 종료처리 완료</td>
<td>서비스 종료 요청에 대한 내부 종료 처리가 완료되었음을 알린다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>8</td>
<td>Action 수신</td>
<td>대화에서 현재 실행중인 앱의 ActionCode (대화 SDK: Intent명) 수신시 해당 Action 을 전달한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>9</td>
<td>TTS 중단</td>
<td>TTS를 중단한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>10</td>
<td>음성 필터 설정</td>
<td>Keyword Spotting(예: 기가지니), 이후 발화 내용 중 App에서 Catch하고자 하는 단어를 설정한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>11</td>
<td>음성 필터 삭제</td>
<td>음성 필터 설정을 제거한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>12</td>
<td>음성 필터 결과 수신</td>
<td>음성 필터에 설정한 단어가 발화 내용에 포함될 경우 콜백으로 전달한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>13</td>
<td>화자식별 목소리 등록 수신</td>
<td>화자식별/인증 목소리 등록 결과를 수신한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>14</td>
<td>음성인식 도메인 설정</td>
<td>음성인식 도메인을 설정한다.</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>15</td>
<td>도메인설정 타임아웃 수신</td>
<td>도메인 설정 타임아웃 이벤트를 수신한다.</td>
<td>Native &rarr; Web</td>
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
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>통화 요청</td>
<td>입력한 번호로 GiGA Genie 의 통화 서비스를 요청한다.</td>
<td>Web &rarr; Native</td>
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
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>데이터네임스페이스 생성 API</td>
<td>G-Box 의 특정 앱에 네임스페이스를 생성한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>2</td>
<td>데이터네임스페이스 삭제 API</td>
<td>G-Box 의 특정 앱에 생성된 네임스페이스를 삭제한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>데이터조회 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 데이터를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>4</td>
<td>데이터설정 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 데이터를 설정한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>5</td>
<td>데이터삭제 API</td>
<td>G-Box 의 특정 앱의 특정 네임스페이스의 특정 Key 에 대한 Key-Data 를 삭제한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>6</td>
<td>Key 찾기 API</td>
<td>G-Box 의 특정 앱/네임스페이스에서 text 로 Key 를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
</tbody>
</table>
<h2>5. G-Box 정보 관리 (Namespace: gigagenie.appinfo)</h2>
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
<td>AppID 조회</td>
<td>G-Box 의 해당 App 에 대한 ID 를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>2</td>
<td>AuthKey 조회</td>
<td>G-Box 의 해당 App 에 설정된 AuthKey 를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>AuthKey 설정</td>
<td>G-Box 의 해당 App 의 AuthKey 를 설정한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>4</td>
<td>AuthKey 삭제</td>
<td>G-Box 의 해당 App 의 AuthKey 를 삭제한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>5</td>
<td>Push 보내기</td>
<td>Companion App 또는 다른 G-Box 에 Push 메시지를 보낸다.</td>
<td>Web &rarr; Native &rarr; Mobile App</td>
</tr>
<tr>
<td>6</td>
<td>Screen 제한 조회 API</td>
<td>Screen 이용이 제한되는지 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>7</td>
<td>우리집 주소 조회</td>
<td>Companion App 에서 설정한 우리집 주소를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>8</td>
<td>User 정보 조회</td>
<td>ContainerID에 대한 User 정보를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>9</td>
<td>User 설정 정보 조회</td>
<td>사용자가 설정한 정보를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>10</td>
<td>주소록 조회</td>
<td>간편송금등을 위한 주소록을 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>11</td>
<td>상세주소 조회</td>
<td>Companion App 에서 설정한 우리집 상세 주소를 조회한다. </td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>12</td>
<td>계정변경Event 수신</td>
<td>계정변경 이벤트를 수신한다. </td>
<td>Native &rarr; Web</td>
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
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Mute 이벤트</td>
<td>Mute/unMute 해제 이벤트 전달 

**(Mandatory)**
</td>
<td>Native &rarr; Web</td>
</tr>
<tr>
<td>2</td>
<td>소프트키보드 표시</td>
<td>화면에 소프트 키보드를 표시한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>리모콘키 이벤트 수신</td>
<td>리모콘키 이벤트를 수신한다.</td>
<td>Native &rarr; Web</td>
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
</tr>
<tr>
<td>2</td>
<td>OTV 결제 토큰 요청</td>
<td>OTV 결제 토큰을 요청한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>OTV 결제 인증-결제 토큰 요청</td>
<td>OTV 결제를 위한 인증-결제 토큰을 요청한다.</td>
<td>Web &rarr; Native</td>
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
</tr>
<tr>
<td>2</td>
<td>영상인식 서비스 중지</td>
<td>영상인식 서비스를 중지한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>영상인식 정보 수신</td>
<td>영상인식 정보를 수신한다.</td>
<td>Native &rarr; Web</td>
</tr>
</tbody>
</table>

<h2>9. Admin API (Namespace: gigagenie.admin)</h2>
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
<td>앱 인증정보 조회</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다. </td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>2</td>
<td>앱AuthKey 정보 삭제</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다. </td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>3</td>
<td>앱설정 데이터 삭제</td>
<td>AuthKey가 설정된 앱 리스트를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
<tr>
<td>4</td>
<td>앱 설정 정보 조회</td>
<td>특정 앱의 상세 정보(인증, 데이터유무)를 조회한다.</td>
<td>Web &rarr; Native</td>
</tr>
</tbody>
</table>
