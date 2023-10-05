# 구성

- [SDK 설치방법](./SDK-설치-가이드#sdk-설치방법)
- [SDK 초기화 하기](./SDK-설치-가이드#sdk-초기화-하기)
- [Application.ActivityLifecycleCallbacks 관련 가이드](./SDK-설치-가이드#applicationactivitylifecyclecallbacks-관련-가이드)

---

## SDK 설치방법

- gradle 을 이용한 설치
  - 프로젝트 수준의 build.gradle 파일에 Maven Central 저장소를 추가합니다.
  - 설치 후 정상적으로 앱 빌드가 되는지 확인합니다.

1. **루트 모듈의** build.gradle 파일에 다음 코드를 추가하고 `Sync Now` 를 이용해 SDK 를 설치합니다.

```gradle
...(생략)...

repositories {
    mavenCentral()
}

...(생략)...
```

2. **앱 모듈의** build.gradle 파일에 다음 코드를 추가하고 `Sync Now` 를 이용해 SDK 를 설치합니다.

```gradle
dependencies {
    ...(생략)...

    implementation 'com.acecounter.ace:ACE:02.08.01'

    ...(생략)...
}
apply plugin: 'com.google.gms.google-services'
```

---

## SDK 초기화 하기

- AndroidManifest.xml 에 `Application` 클래스가 없을 경우 아래와 같이 추가 합니다.

```xml
<application android:name=".MyApplication"/>
```

- Application 클래스에서 `초기화`하기:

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

## Application.ActivityLifecycleCallbacks 관련 가이드

- SDK내부에서 기본적으로 [ActivityLifecycleCallbacks](https://developer.android.com/reference/android/app/Application.ActivityLifecycleCallbacks.html)를 사용합니다.
- [ActivityLifecycleCallbacks](https://developer.android.com/reference/android/app/Application.ActivityLifecycleCallbacks.html)를 사용하면 `Activity.onCreate()` 마다 [ACSDK.send(new IACParamsTrackEvent(...))](./페이지-뷰-관련#send) 수집 코드를 추가하지않아도 `Application.ActivityLifecycleCallbacks.onActivityCreated()` 에서 Activity 클래스 이름으로 `IACParamsTrackEvent`를 수집 합니다.
- **주의**
  - [ActivityLifecycleCallbacks](https://developer.android.com/reference/android/app/Application.ActivityLifecycleCallbacks.html)를 사용할 경우 원하지 않는 Activity가 반복해서 수집될 수 있습니다.
  - 이를 방지하기 위해서는 아래와 같이 SDK 초기화시 `setGather(false)` 를 사용합니다.
  - [ActivityLifecycleCallbacks](https://developer.android.com/reference/android/app/Application.ActivityLifecycleCallbacks.html)를 비활성화한 경우 수집하려는 `Activity.onCreate()` 마다 [ACSDK.send(new IACParamsTrackEvent(...))](./페이지-뷰-관련#send) 수집 코드를 추가해주세요.

```java
// in java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        AceConfiguration configuration = new AceConfiguration.AceConfigurationBuilderForOne(this)
                .setKey("YOUR_ACECOUNTER_GCODE")
                .setGather(false)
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
            .setGather(false)
            .build()
        ACSDK.configure(configuration)
    }
}
```

#### ActivityLifecycleCallbacks 사용시 Activity 난독화(ProGuard/DexGuard) 룰 수정

- ProGuard/DexGuard를 사용하실 경우 Activity 이름이 변경되어 통계화면에서 이를 확인하는데 어려움이 발생할 수 있습니다.
- ProGuard/DexGuard 사용시 Activity 이름에 대해 아래 룰을 추가하여 난독화되는 것을 예방할 수 있습니다.

##### 룰 추가

- `proguard-rules.pro`에 아래 문구 추가합니다.
- **Activity** 단어를 포함한 클래스 명의 난독화를 제외시켜 통계 화면에서 Activity의 고유이름을 유지합니다.

```text
-keepnames class **Activity
```
