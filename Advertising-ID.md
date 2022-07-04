# 구성

- [Google 광고 ID(AAID) 설정](./Advertising-ID#google-광고-idaaid-설정)
- [API 가이드](./Advertising-ID#api-가이드)
  - [setAdvertisingIdentifier](./Advertising-ID#setadvertisingidentifier)

---

# Google 광고 ID(AAID) 설정

- Google 광고 ID(AAID) 사용을 위해 manifest 파일에 아래 normal permission 을 선언해주세요
  - `<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>`
- SDK 내부에서는 `AdvertisingIdClient`를 이용해 AAID를 얻고 있습니다.
- 수동으로 설정하는 경우
  1. 앱이 시작된 후 사용자가 광고 ID를 재설정할 수 있으므로 앱에서 ID 값을 확인해야 할 때마다 수동으로 설정해야합니다.
      - SDK 내부에서는 초기화시 1회만 얻습니다.
  2. 앱에서 다른 방법을 사용하여 필요한 광고 ID를 얻는 경우 SDK에 수동으로 AAID를 설정할 수 있습니다.
      - SDK 초기화 직후 사용시에는 callback 기능이 포함된 [초기화 메서드](./API-초기화#configurewithcallbackaceconfiguration-icallbackoface)를 이용해 설정하세요.
  

```java
import com.google.android.gms.ads.identifier.AdvertisingIdClient;
import com.google.android.gms.ads.identifier.AdvertisingIdClient.Info;

...(중략)...
new Thread(new Runnable() {
    @Override
    public void run() {
        AdvertisingIdClient.Info adInfo = null;
        try {
            adInfo = AdvertisingIdClient.getAdvertisingIdInfo(getApplicationContext());
            String gaid = adInfo.getId();
            boolean isLAT = adInfo.isLimitAdTrackingEnabled();
            
            ACSDK.setAdvertisingIdentifier(getApplicationContext(), gaid);
        } catch (Exception e) {
            Log.e('MySampleApp', e.toString());
        }
    }
}).start();
```

---

# API 가이드

## setAdvertisingIdentifier

### 메서드

```java
public static void setAdvertisingIdentifier(@NonNull final Context context, 
                                            @Nullable String advertisingIdentifier)
```

### 매개변수

- context: getApplicationContext() 로 얻을 수 있는 context
- advertisingIdentifier: The advertising ID
