- NHN DATA 분석시스템으로 로그 전송을 목적으로 하는 library 입니다.
  - 이후 가이드에서는 library 를 SDK 로 통칭합니다.

## 사용 가능 환경

- minSdkVersion: 21 (안드로이드 5.0 롤리팝)
- targetSdkVersion: 33 (안드로이드 13 티라미수)
  - [Google Play 앱의 대상 API 수준 요구사항](https://support.google.com/googleplay/android-developer/answer/11926878)
- java/kotlin
  - java를 기반으로 작성된 SDK
- **네트워크 연결 필수**(오프라인 사용 불가)

## AAID 사용을 위해 manifest 파일에 아래 normal permission 을 선언해주세요

- com.google.android.gms.permission.AD_ID
  - [Play Console Help](https://support.google.com/googleplay/android-developer/answer/6048248?hl=en)

## AndroidX 지원 설정 방법

- gradle.properties 파일에 다음 설정 추가
- [AndroidX로 이전](https://developer.android.com/jetpack/androidx/migrate)

<pre><code>android.useAndroidX=true</code></pre>

## SDK 내부에서 사용중인 permission

- android.permission.INTERNET
- android.permission.ACCESS_NETWORK_STATE

## 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - <https://policy.acecounter.com>
  - <https://gmb.acecounter.com/mac>
  - <https://cr.acecounter.com/Mobile>
