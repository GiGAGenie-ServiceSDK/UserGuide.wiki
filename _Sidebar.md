# UserGuide
* [개요][1. 개요]
* [일반사항][2. 일반사항]
* [참고사항][5. 참고사항]
* [통합개발환경][8. 통합개발환경]
* [Appendix][6. 별첨]
* [기가지니 웹앱 로그 관리 가이드](https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/7.%EA%B8%B0%EA%B0%80%EC%A7%80%EB%8B%88-%EC%9B%B9%EC%95%B1-%EB%A1%9C%EA%B7%B8-%EA%B4%80%EB%A6%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)
* [API 전체 보기][3. Namespace별 서비스 제공 목록]
* **API초기화**
  * [gigagenie.init][4.1.1]
  * [gigagenie.init.changeContainerId][4.1.2]
  * [gigagenie.init.onAppStatusChange][4.1.3]
  * ~~[gigagenie.init.startBgAction][4.1.5]~~
  * ~~[gigagenie.init.stopBgAction][4.1.6]~~
  * ~~[gigagenie.init.checkBgAction][4.1.7]~~
  * ~~[gigagenie.init.startFgAction][4.1.8]~~
  * ~~[gigagenie.init.stopFgAction][4.1.9]~~
  * ~~[gigagenie.init.checkFgAction][4.1.10]~~
  * ~~[gigagenie.init.fgCall][4.1.11]~~
  * ~~[gigagenie.init.onFgCall][4.1.12]~~
  * ~~[gigagenie.init.bgCall][4.1.13]~~
  * ~~[gigagenie.init.onBgCall][4.1.14]~~
  * [gigagenie.init.runApp][4.1.15]
* **Voice API**
  * [voice.getVoiceText][4.2.1]
  * [voice.sendTTS][4.2.2]
  * [voice.onVoiceCommand][4.2.3]
  * [voice.setKwsVoiceRecv][4.2.4]
  * [voice.onSelectedIndex][4.2.5]
  * [voice.onRequestClose][4.2.6]
  * [voice.svcFinished][4.2.7]
  * [voice.onActionEvent][4.2.8]
  * [voice.stopTTS][4.2.9]
  * [voice.setVoiceFilter][4.2.10]
  * [voice.resetVoiceFilter][4.2.11]
  * [voice.onVoiceFilterMsg][4.2.12]
  * [voice.onRegToneResults][4.2.13]
  * [voice.setVoiceRecogDomain][4.2.14]
  * [voice.onVocDomainTimeout][4.2.15]
* **Call API**
  * [call.requestCall][4.3.1]
* **데이터 관리**
  * [appdata.createNameSpace][4.4.1]
  * [appdata.destroyNameSpace][4.4.2]
  * [appdata.getKeyData][4.4.3]
  * [appdata.setKeyData][4.4.4]
  * [appdata.delKeyData][4.4.5]
  * [appdata.findKeys][4.4.6]
* **G-Box 정보 관리 API**
  * [appinfo.getContainerId][4.5.1]
  * [appinfo.getAuthKey][4.5.2]
  * [appinfo.setAuthKey][4.5.3]
  * [appinfo.delAuthKey][4.5.4]
  * [appinfo.sendPushMsg][4.5.5]
  * [appinfo.getScreenLimit][4.5.6]
  * [appinfo.getAddress][4.5.7]
  * [appinfo.getUserInfo][4.5.8]
  * [appinfo.getUserSetInfo][4.5.9]
  * [appinfo.queryAddressBook][4.5.10]
  * [appinfo.getAddressDetail][4.5.11]
  * [appinfo.onChangeUser][4.5.12]
  * [appinfo.showRegistUI][4.5.13]
  * [appinfo.clearRegistUI][4.5.14]
* **Media API**
  * [media.onMuteRequest][4.6.1]
  * [media.showSoftKeyboard][4.6.2]
  * [media.onRemoteKeyEvent][4.6.3]
  * [media.startRecordAudio][4.6.4]
  * [media.onVoiceRecordComplete][4.6.5]
  * [media.stopRecordAudio][4.6.6]
  * [media.createChannel][4.6.7]
  * [media.destroyChannel][4.6.8]
  * [media.startWebRTCAudio][4.6.9]
  * [media.stopWebRTCAudio][4.6.10]
  * [media.keepaliveChannel][4.6.11]
  * [media.onChannelEvent][4.6.12]
  * [media.getOTVChannel][4.6.13]
  * [media.setOTVChannel][4.6.14]
  * [media.sendMsgToOTVWebApp][4.6.15]
  * [media.onOTVWebAppMsg][4.6.16]
  * [media.onSoftKeyEvent][4.6.17]
* **Payment API**
  * [payment.otvCheckUser][4.7.1]
  * [payment.otvReqPayToken][4.7.2]
  * [payment.otvReqPayTokenWithAuth][4.7.3]
  * [payment.getOtvSaid][4.7.4]
* **Vision API**
  * [vision.startFaceAnalysis][4.8.1]
  * [vision.stopFaceAnalysis][4.8.2]
  * [vision.onFaceAnalysisResult][4.8.3]
* **통계 API**
  * [stat.trackEvent][4.9.1]
* **Admin API**
  * [admin.getAuthAppList][4.10.1]
  * [admin.delAuthKey][4.10.2]
  * [admin.delAppData][4.10.3]
  * [admin.getAppSetFlag][4.10.4]

[4.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.1-API-%EC%B4%88%EA%B8%B0%ED%99%94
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
[4.2.13]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onRegToneResults
[4.2.14]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setVoiceRecogDomain
[4.2.15]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onVocDomainTimeout
[4.2.16]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.setStreamingRecognize
[4.2.17]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/voice.onStreamingRecognize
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
[4.6.17]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/media.onSoftKeyEvent

[4.7]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.7-Payment-API
[4.7.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvCheckUser
[4.7.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvReqPayToken
[4.7.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.otvReqPayTokenWithAuth
[4.7.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/payment.getOtvSaid

[4.8]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.8-Vision-API
[4.8.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.startFaceAnalysis
[4.8.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.stopFaceAnalysis
[4.8.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/vision.onFaceAnalysisResult

[4.9]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.9-%ED%86%B5%EA%B3%84-API
[4.9.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/stat.trackEvent

[4.10]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.10-Admin-API
[4.10.1]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.getAuthAppList
[4.10.2]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.delAuthKey
[4.10.3]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.delAppData
[4.10.4]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/admin.getAppSetFlag

[What's New?]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/What's-New%3F
[1. 개요]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EA%B0%9C%EC%9A%94
[2. 일반사항]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%9D%BC%EB%B0%98%EC%82%AC%ED%95%AD
[3. Namespace별 서비스 제공 목록]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/API-%EC%A0%84%EC%B2%B4-%EB%B3%B4%EA%B8%B0
[4. API설명]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/4.-API-%EC%84%A4%EB%AA%85
[5. 참고사항]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%EC%B0%B8%EA%B3%A0%EC%82%AC%ED%95%AD
[6. 별첨]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/Appendix
[7. PDF 이용가이드]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/blob/master/GiGA%20Genie%20Service%20SDK%20Guide_v1.4.pdf
[8. 통합개발환경]: https://github.com/GiGAGenie-ServiceSDK/UserGuide/wiki/%ED%86%B5%ED%95%A9%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD