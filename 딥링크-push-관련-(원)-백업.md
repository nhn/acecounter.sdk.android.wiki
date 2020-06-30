# 구성

- [딥링크](<./딥링크-push-관련-(원)#딥링크>)
- [Push](<./딥링크-push-관련-(원)#Push>)
- [딥링크/Push](<./딥링크-push-관련-(원)#딥링크push>)
- [Install Receiver](<./딥링크-push-관련-(원)#install-receiver>)

---

# 딥링크

- 딥링크에 유입될 **AndroidManifest.xml**의 `Activity`에 아래의 정보를 추가:

```xml
<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:host="open"
            android:scheme="ACE123456"
            tools:ignore="AppLinkUrlError" />
    </intent-filter>
</activity>
```

> 딥링크 scheme는 반드시 대문자 `ACE + 고객 서비스 아이디` 로 구성해야 합니다.  
> [딥링크 테스트 하기](./FAQ#q-딥링크deeplink동작을-확인하고-싶습니다)

---

# Push

- 정상적으로 Push 알림이 수신이 가능한 환경에서 연동합니다.
- 앱에서 Push 알림 선택시 이후 처리를 위한 intent 코드 가운데 `ACE SDK의 Push API` 를 호출해야합니다.

## FCM(Firebase Cloud Messaging)

- Push 유입 정보를 추출하기 위하여 `onMessageReceived`에 `ACSDK.push()`를 추가

### 메서드

```java
public static void push(@NonNull Intent intent,
                        @Nullable Map<String, String> data)
```

### 매개변수

- intent: push를 처리할 Activity 호출을 위해 생성한 Intent
- data: `RemoteMessage` 파라미터의 getData() 리턴 값

### 예제코드

```java
public class MyFirebaseMessagingService extends FirebaseMessagingService {
    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        super.onMessageReceived(remoteMessage);

        Intent intent = new Intent(this, MainActivity.class);
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);

        //코드 삽입
        if (remoteMessage.getData().size() > 0) {
            ACSDK.push(intent, remoteMessage.getData());
        }

        PendingIntent pendingIntent = PendingIntent.getActivity(this, 0, intent, PendingIntent.FLAG_ONE_SHOT);
        //...중략...
    }
}
```

- [FCM으로 마이그레이션 하기](https://developers.google.com/cloud-messaging/android/android-migrate-fcm)

---

# 딥링크/Push

- 딥링크, push로 인한 앱 실행 시 전달받은 정보를 전송합니다.
- 딥링크, push를 처리할 Activity의 onNewIntent 함수에 `ACSDK.onNewIntent()` 추가 바랍니다.

## 메서드

```java
public static void onNewIntent(@Nullable Intent intent)
```

### 예제코드

```java
@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
    ACSDK.onNewIntent(intent);
}
```

---

# Install Receiver

- [Play 설치 리퍼러 라이브러리](https://developer.android.com/google/play/installreferrer/library?hl=ko) 를 이용
  - [lib 연동 방법](https://developer.android.com/google/play/installreferrer/library?hl=ko#dependencies)
- 사용자가 작성한 AppApplication 에 아래 예제코드를 참고하시기 바랍니다.

### 메서드

```java
public static void setInstallReferrer(@Nullable String referrer)
```

### 예제코드

```java
public class AppApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();
        // ...중략...

        // install referrer
        final InstallReferrerClient referrerClient = InstallReferrerClient.newBuilder(this).build();
        referrerClient.startConnection(new InstallReferrerStateListener() {
            @Override
            public void onInstallReferrerSetupFinished(int responseCode) {
                switch (responseCode) {
                    case InstallReferrerClient.InstallReferrerResponse.OK:
                        // Connection established
                        Log.v(TAG_SampleApp, "referrerClient status: Connection established");
                        try {
                            final ReferrerDetails response = referrerClient.getInstallReferrer();
                            final String referrer = response.getInstallReferrer();
                            ACSDK.setInstallReferrer(referrer);
                        }
                        catch (RemoteException ex) {
                            ex.printStackTrace();
                        }
                        break;
                    case InstallReferrerClient.InstallReferrerResponse.FEATURE_NOT_SUPPORTED:
                        // API not available on the current Play Store app
                        Log.v(TAG_SampleApp, "referrerClient status: API not available on the current Play Store app");
                        break;
                    case InstallReferrerClient.InstallReferrerResponse.SERVICE_UNAVAILABLE:
                        // Connection could not be established
                        Log.v(TAG_SampleApp, "referrerClient status: Connection could not be established");
                        break;
                }
            }

            @Override
            public void onInstallReferrerServiceDisconnected() {
                // Try to restart the connection on the next request to
                // Google Play by calling the startConnection() method.
                Log.v(TAG_SampleApp, "referrerClient status: InstallReferrerClient disConnected.");
            }
        });
    }
}
```

[Install Referrer 테스트 하기](./FAQ#q-배포-전-설치-유입install-referrer동작을-확인하고-싶습니다)
