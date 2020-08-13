# 구성

- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [configure](./API-초기화#configure)

---

# SDK 초기화 하기

- SDK 를 ACE Counter 에서 할당 받은 gcode 로 초기화하고 로그전송을 위한 사전 작업을 처리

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
