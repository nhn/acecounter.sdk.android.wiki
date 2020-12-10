# 구성

- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [configure](./API-초기화#configure)

---

# SDK 초기화 하기

- SDK 를 ACE Counter 에서 할당 받은 gcode 로 초기화하고 로그전송을 위한 사전 작업을 처리
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **안드로이드 모바일 앱 서비스로 할당 받은 GCODE를** 사용하셔야 합니다.
  - Web, iOS의 GCODE와 혼용하시면 옳바른 분석이 되지 않습니다.

### 사용자가 작성한 Application 클래스의 **onCreate 함수에 삽입**

```java
// in java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        AceConfiguration configuration = new AceConfiguration.AceConfigurationBuilderForOne(this)
                .setKey("YOUR_ACECOUNTER_GCODE")
                .build();
        ACSDK.configure(configuration);
    }
}
```

```kotlin
// in kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val configuration = AceConfiguration.AceConfigurationBuilderForOne(this)
            .setKey("YOUR_ACECOUNTER_GCODE")
            .build()
        ACSDK.configure(configuration)
    }
}
```

---

# API 가이드

### configure

- AceConfiguration 클래스를 이용해 SDK를 초기화(필수)

### 메서드

```java
public static void configure(@NonNull final AceConfiguration configuration)
```

### 매개변수

- configuration: AceConfigurationBuilderForOne.build() 로 생성된 AceConfiguration 객체(필수)

### 예제코드

```java
ACSDK.configure(configuration);
```
