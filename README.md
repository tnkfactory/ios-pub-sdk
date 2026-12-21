# TnkFactory Pub SDK (iOS)

Tnk Pub SDK는 Tnk의 광고 네트워크 상에서 광고앱 이나 매체앱을 개발하기 위하여 제공되는 통합된 SDK이며 아래의 기능들을 사용하실 수 있습니다.

* 전면광고(Interstitial Ad)
* 배너광고(Banner Ad)
* 네이티브 광고(Native Ad)
* 비디오 광고(Video Ad)

## iOS

### iOS Guide

[iOS 가이드 문서](./iOS_Guide.md)

### Migration Guide

[Migration 가이드 문서](./Migration_Guide.md)

### Update Notice
* 2026.12.21 v.1.30
  * 1.29 와 같은 내용. 전면·리워드 동영상 광고를 상태바 영역(safe area 포함)까지 채운 전체 화면으로 표시 (별도 설정 불필요)
  * 1.29 를 이미 받은 환경은 CocoaPods·SPM 캐시에 이전 파일이 남아 있을 수 있으니 1.30 으로 올려 사용
* 2026.12.18 v.1.29
  * 전면·리워드 동영상 광고가 광고 load 시점의 창 방향(가로/세로)에 맞는 소재를 요청 (iPad 포함). 화면과 소재 비율이 다르면 축소·여백(딤)으로 출력
  * iPad 창 크기 변경·회전 시 재생 중인 광고를 다시 배치
  * 리워드 동영상: 적립 요청을 닫기(X) 버튼 노출 약 2초 전에 전송하도록 개선, 적립 요청·영상 종료 후에는 닫기 확인창 미표시
  * 영상이 닫기 버튼 노출 시간보다 짧을 때 닫기 버튼이 나타나지 않던 문제 수정
  * 리워드 동영상: `onVideoCompletion` 이 광고 1건에 한 번만 호출되도록 수정, 보상이 없는 전면 동영상에서는 적립 요청을 보내지 않음
  * 배너: 자동 갱신 시 동일한 TNK 광고이면 갱신·노출 생략
  * 전면·리워드 동영상 광고를 상태바 영역(safe area 포함)까지 채운 전체 화면으로 표시 (2026.12.21 재배포 반영, 별도 설정 불필요)
* 2026.12.08 v.1.28
  * 최소 지원 버전 iOS 15.0 으로 변경
  * iOS 27 / Xcode 27 지원, iPhone Duo(폴더블) 대응
  * 리워드 동영상: 재생 중 백그라운드 전환·화면 크기 변경(접기/펼치기, 회전) 시 onVideoCompletion·onClose 콜백이 누락되던 문제 수정
  * 전면·리워드 동영상: 화면 회전·크기 변경 시 광고 비율이 바뀌던 문제 수정, 닫기 버튼이 시스템 영역과 겹치지 않도록 개선
  * 배너: 광고 없음 응답 후 광고 갱신이 멈추던 문제 수정
  * ATT 상태에 따른 광고 추적 제한 값 전달 개선
* 2025.11.17 v.1.22
  * 영상 광고 관련 버그 수정
* 2024.09.09 v.1.20
  * 배너 레이아웃 구성 개선
* 2024.08.14 v.1.19
  * TnkBannerADView 광고 imporession 고도화
* 2024.06.14 v.1.18
  * TnkBannerAdView 버그 수정
* 2024.05.21 v.1.16
  * TnkBannerAdView 버그 수정
* 2024.04.25 v.1.15
  * Privacy menifest 정리
* 2024.02.21 v.1.14
  * Privacy menifest 추가
  * SDK 서명
  * 다이나믹 라이브러리 변환
* 2023.09.14 v.1.12
  * TnkBannderAdView 내부 버그 수정
* 2023.03.09 v.1.11
  * nativeAdItem 에 onShow() listener 호출로직의 버그 수정
  * Reward Video 광고 기능 추가
* 2023.03.07 v.1.10
  * nativeAdItem 에 onShow() listener 호출되도록 수정
  * bannerAdItem 에 visibility check 로직 추가
* 2023.02.27 v.1.09
  * memory leak 수정
  * dynamic library -> static library (framework 의 Embed 설정을 Do Not Embed 로 설정)
  * nativeAdItem에 CTA, 광고제공자 로고이미지, 광고 정책 page url 가져오는 API 추가
  * nativeAdItem 에 여러개의 clickView 를 지정할 수 있는 기능 추가
  * bannerAdItem 에 onShow() listener 호출되도록 수정
  * video play 종료시점 crash 되는 버그 수정
* 2022.10.28
  * v.1.07 업데이트
    * tnk_pub_id 값을 info.plist 가 아니라 코딩으로 설정할 수 있는 기능 제공 
* 2022.07.18
  * v.1.06 업데이트
    * 노출 처리 관련 내부 버그 수정
* 2022.06.28
  * v.1.05 업데이트
    * 노출 처리 관련 내부 버그 수정
* 2022.05.20 
  * v1.03 업데이트
    *  SDK 내부 Base URL 변경
* 2022.04.21 
  * v1.02 업데이트
    *  impression 이 누락되는 버그 수정
* 2022.02.09 
  * v1.01 업데이트
    *  신규 출시

