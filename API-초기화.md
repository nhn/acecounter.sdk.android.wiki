# 구성

- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [configure](./API-초기화#configure)
  - [configureWithCallback(AceConfiguration, ICallbackOfACE)](./API-초기화#configurewithcallbackaceconfiguration-icallbackoface)

---

# SDK 초기화 하기

- AAID 사용을 위해 manifest 파일에 아래 normal permission 을 선언해주세요
  - `<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>`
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

### configureWithCallback(AceConfiguration, ICallbackOfACE)

- AceConfiguration 클래스를 이용해 SDK를 초기화(필수)
- SDK 초기화 결과 및 초기화 후 실행할 callback 명령문을 사용자가 작성할수 있습니다.

### 메서드

```java
@MainThread
public static void configureWithCallback(@NonNull final AceConfiguration configuration,
                                         @Nullable final ICallbackOfACE doneWorkCallback)
```

### 매개변수

- config: ACE Counter 에서 할당받은 gcode 로 초기화 합니다.(필수)
- ICallbackOfACE.completed(@Nullable JSONObject result): SDK 초기화 성공시 callback 호출, results 파라미터에 성공과 과련된 정보 포함 (선택, null 가능)
- ICallbackOfACE.failed(@Nullable JSONObject result): SDK 초기화 실패시 callback 호출, results 파라미터에 실패와 과련된 정보 포함 (선택, null 가능)

### callback 파라미터 result 정보

##### 초기화 성공

1. 정상적으로 ACE 서버와 통신 완료한 경우

| key                       | value                                       | type       | remark                                                      |
| ------------------------- | ------------------------------------------- | ---------- | ----------------------------------------------------------- |
| taskHash                  | 13833916638345                              | String     | SDK debug를 위한 값                                         |
| code                      | 200                                         | int        | 결과코드                                                    |
| result                    | success                                     | String     | 결과 성공 여부                                              |
| message                   | done                                        | String     | 결과 메세지                                                 |
| response                  |                                             | JSONObject | controlTower, responseCode, AppKeyForLNC 서브 key 들의 상위 |
| responseCode              | 200                                         | int        | response 의 서브, Http 응답 코드                            |
| AppKeyForLNC              | received<br>don't received<br>don't existed | String     | response 의 서브, SDK debug 정보                            |
| controlTower              |                                             | JSONObject | response 의 서브, SDK 정보                                  |
| isCompletePolicy          | true/false                                  | Boolean    | controlTower 의 서브, SDK debug 정보                        |
| isForceStop               | true/false                                  | Boolean    | controlTower 의 서브, SDK debug 정보                        |
| isInstallReferrerWaitDone | true/false                                  | Boolean    | controlTower 의 서브, SDK debug 정보                        |
| isSDKEnabled              | true/false                                  | Boolean    | controlTower 의 서브, SDK debug 정보                        |

##### 초기화 실패

1. 이미 초기화 된 경우

- 대처법: 앱 실행시 SDK 초기화를 2회 이상하고 있지 않은지 확인합니다.

| key      | value                                      | type   | remark              |
| -------- | ------------------------------------------ | ------ | ------------------- |
| taskHash | 13833916638345                             | String | SDK debug를 위한 값 |
| code     | 1000                                       | int    | 결과코드            |
| result   | fail                                       | String | 결과 성공 여부      |
| message  | Already set to '사용자가 입력한 key 내용'. | String | 결과 메세지         |

2. SDK 작동 과정중 오류 발생

- 대처법
  - 앱 재실행 바랍니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                                     | type   | remark              |
| -------- | ----------------------------------------- | ------ | ------------------- |
| taskHash | 13833916638345                            | String | SDK debug를 위한 값 |
| code     | 1001/1002/1003/1004                       | int    | 결과코드            |
| result   | fail                                      | String | 결과 성공 여부      |
| message  | was occurred exception at request policy. | String | 결과 메세지         |

3. SDK 초기화 과정에 문제가 발생

- 대처법
  - SDK 초기화 코드를 AppApplication 클래스의 onCreate() 함수에 작성했는지 확인합니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                               | type   | remark              |
| -------- | ----------------------------------- | ------ | ------------------- |
| taskHash | 13833916638345                      | String | SDK debug를 위한 값 |
| code     | 1011                                | int    | 결과코드            |
| result   | fail                                | String | 결과 성공 여부      |
| message  | SDK is maybe that don't initialize. | String | 결과 메세지         |

4. SDK 가 비활성화 된 경우

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 앱 재실행 바랍니다.

| key      | value                                      | type   | remark              |
| -------- | ------------------------------------------ | ------ | ------------------- |
| taskHash | 13833916638345                             | String | SDK debug를 위한 값 |
| code     | 1012                                       | int    | 결과코드            |
| result   | fail                                       | String | 결과 성공 여부      |
| message  | Maybe disabled SDK or not implemented api. | String | 결과 메세지         |

5. ACE 서버와 통신시 네트워크 오류

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 앱 재실행 바랍니다.

| key      | value                | type   | remark              |
| -------- | -------------------- | ------ | ------------------- |
| taskHash | 13833916638345       | String | SDK debug를 위한 값 |
| code     | 1005                 | int    | 결과코드            |
| result   | fail                 | String | 결과 성공 여부      |
| message  | 네트워크 실패 메세지 | String | 결과 메세지         |

6. SDK 작동 과정중 오류 발생

- 대처법
  - 앱 재실행 바랍니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value               | type   | remark              |
| -------- | ------------------- | ------ | ------------------- |
| taskHash | 13833916638345      | String | SDK debug를 위한 값 |
| code     | 1013                | int    | 결과코드            |
| result   | fail                | String | 결과 성공 여부      |
| message  | can not invoke API. | String | 결과 메세지         |

### 예제코드

```java
AceConfiguration configuration = new AceConfiguration.AceConfigurationBuilderForOne(this)
                                                        .setKey("YOUR_ACECOUNTER_GCODE")
                                                        .build();
ACSDK.configureWithCallback(configuration, new ICallbackOfACE() {
    @Override
    public void completed(@Nullable JSONObject result) {
        try {
            if (result != null) {
                Log.d("TAG_SampleApp", result.toString(2));
            }
            else {
                Log.d("TAG_SampleApp", "result is null.");
            }

            Log.d("TAG_SampleApp", "ACSDK.isEnableSDK(): " + ACSDK.isEnableSDK());
            Log.d("TAG_SampleApp", "ACSDK.getSdkDetails(): " + ACSDK.getSdkDetails().toString(2));
        }
        catch (JSONException ex) {
            ex.printStackTrace();
        }
    }

    @Override
    public void failed(@Nullable JSONObject result) {
        try {
            if (result != null) {
                Log.d("TAG_SampleApp", result.toString(2));
            }
            else {
                Log.d("TAG_SampleApp", "result is null.");
            }

            Log.d("TAG_SampleApp", "ACSDK.isEnableSDK(): " + ACSDK.isEnableSDK());
            Log.d("TAG_SampleApp", "ACSDK.getSdkDetails(): " + ACSDK.getSdkDetails().toString(2));
        }
        catch (JSONException ex) {
            ex.printStackTrace();
        }
    }
});
```

```kotlin
// in kotlin
class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val configuration = AceConfiguration.AceConfigurationBuilderForOne(this)
                                                .setKey("YOUR_ACECOUNTER_GCODE")
                                                .build()
        ACSDK.configureWithCallback(configuration, (object: ICallbackOfACE {
            override fun completed(result: JSONObject?) {
                result?.let {
                    Log.d("TAG_SampleApp", it.toString(2))
                }
                Log.d("TAG_SampleApp", "ACSDK.isEnableSDK(): " + ACSDK.isEnableSDK())
                Log.d("TAG_SampleApp", "ACSDK.getSdkVersion(): " + ACSDK.getSdkVersion())
                Log.d("TAG_SampleApp", "ACSDK.getSdkDetails(): " + ACSDK.getSdkDetails())
            }

            override fun failed(result: JSONObject?) {
                result?.let {
                    Log.d("TAG_SampleApp", it.toString(2))
                }
                Log.d("TAG_SampleApp", "ACSDK.isEnableSDK(): " + ACSDK.isEnableSDK())
                Log.d("TAG_SampleApp", "ACSDK.getSdkVersion(): " + ACSDK.getSdkVersion())
                Log.d("TAG_SampleApp", "ACSDK.getSdkDetails(): " + ACSDK.getSdkDetails())
            }
        }))
    }
}
```
