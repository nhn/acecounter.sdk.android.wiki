# 구성

- [SDK 설치방법](./SDK-설치-가이드#sdk-설치방법)
- [SDK 초기화 하기](./SDK-설치-가이드#sdk-초기화-하기)
- [난독화(ProGuard, DexGuard) 적용 유의점](./SDK-설치-가이드#난독화proguard-dexguard-적용-유의점)

---

## SDK 설치방법

- 다음 2가지 방법중 앱 개발 환경에 적합한 방법을 사용해 설치
- 설치 후 정상적으로 앱 빌드가 되는지 확인합니다.
- gradle 을 이용한 설치
  - 프로젝트 수준의 build.gradle 파일에 Maven Central 저장소를 추가합니다.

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

    implementation 'com.acecounter.ace:ACE:02.02.03'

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

## 난독화(ProGuard, DexGuard) 적용 유의점

- ProGuard나 DexGuard를 사용하여 난독화 하실 경우 Activity 이름이 변경되어 수집 데이터를 분석하는데 어려움이 생기게 됩니다.
- 난독화로 인해 클래스명이 변경될 것에 대비해 다음 2가지 방법을 참고하시기 바랍니다.

### 1) ProGuard 룰 추가

- `proguard-rules.pro`에 아래 룰 추가하기
- **Activity** 단어를 포함한 클래스 명의 난독화를 제외시켜 ACE 분석 집계 화면에서 Activity의 이름을 유지하도록 룰을 추가합니다.

```
-keepnames class **Activity
```

> 참고
> 난독화 룰은 사용자의 상황에 따라 결정해주시면 됩니다. Activity `페이지명`으로 사용됩니다.

### 2) 페이지뷰(PageView) 수집 시 사용자가 구분 가능한 페이지명 입력

- Activity 클래스명까지 `난독화`한 경우
  - 난독화된 클래스 이름은 ACECounter 분석에서 사용되기 때문에 마케팅 자료로 사용시 어려움이 발생할 수 있습니다.
  - SDK 초기화 시 `setGather` 함수를 이용해 `false` 설정하고 사용자가 onCreate/onResume에서 이벤트 이름을 파라미터로 `페이지 뷰` API를 호출해주시기 바랍니다.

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
