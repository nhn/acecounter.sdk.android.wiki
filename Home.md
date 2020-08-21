- ACE Counter 분석시스템으로 로그 전송을 목적으로 하는 SDK 입니다.

## 사용 가능 환경

- minSdkVersion: 17 (jellybeans)
- targetSdkVersion: 29 (Android10)
- java/kotlin
  - java를 기반으로 작성된 SDK
- **네트워크 연결 필수**(오프라인 사용 불가)

## SDK 내부에서 사용중인 permission

- android.permission.INTERNET
- android.permission.ACCESS_NETWORK_STATE

## 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://gmb.acecounter.com/mac
  - https://cr.acecounter.com/Mobile
