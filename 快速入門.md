# 快速入門
這篇文件在於協助你整合AdZodiac廣告平台應用程式介面於你的安卓應用程式。
若你遇到任何問題或困難，請寄信至[daniel.hsieh@droi.com](mailto:daniel.hiseh@droi.com)。

以下為基本整合AdZodiac廣告平台應用程式介面步驟：

1. 申請AdZodiac帳號與廣告單位識別碼
2. 下載AdZodiac安卓應用程式介面
3. 更新你的安卓Manifest
4. 整合應用程式介面至你的應用程式

### 申請AdZodiac帳號與廣告單位識別碼

（敬請期待...）

### 下載AdZodiac安卓應用程式介面
AdZodiac應用程式介面以JAR的形式放在github上面，你只需要更新你的`app`的`build.gradle`裡面的`repositories`和`dependencies`即可。
```gradle
repositories {
    maven{
        url "https://github.com/IDroi/AdZodiac/raw/master/"
    }
}

dependencies {
    compile 'com.idroi:adzodiac:+'
}
```

### 加入Requirements和Dependencies
- Android 4.1 (API version 16) 或者更新版
- android-support-v4.jar, r23
- android-support-annotations.jar, r23
- android-support-v7-recyclerview.jar, r23
- [DroiBaaS-SDK-Android Core Library](https://github.com/DroiBaaS/DroiBaaS-SDK-Android/tree/master/com/droi/sdk/Core) (Core.jar - 放在 github)
- Facebook Ad Library, r4 (audience-network-sdk.jar - 放在 jcenter)
- Flurry Ad Library, r6 (ads.jar - 放在 jcenter)
- Google Play Service Library, r10 (play-services-ads.jar - 放在 jcenter)

打開你的`app`的`build.gradle`以及加入jcenter於你的`repositories`與相關的jar檔於`dependencies`區塊：
```gradle
repositories {
    jcenter()
    maven {
        url "https://github.com/DroiBaaS/DroiBaaS-SDK-Android/raw/master/"
    }
}

dependencies {
    compile 'com.android.support:support-v4:25.0.1'
    compile 'com.android.support:support-annotations:23.1.1'
    compile 'com.android.support:recyclerview-v7:25.0.1'
    compile 'com.droi.sdk:Core:+'
    compile 'com.flurry.android:ads:6.4.2'
    compile 'com.facebook.android:audience-network-sdk:4.+'
    compile 'com.google.android.gms:play-services-ads:10.0.1'
}
```

### 編輯你的安卓應用程式Manifest
在`AndroidManifest.xml`裡的**Permissions**和**Activity**宣告需要被更新來將AdZodiac應用程式介面整合至你的應用程式。

宣告下列的`uses-permission`標籤：
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```

宣告下列的`activity`標籤於你的`<application>`：
```xml
<activity android:name="com.adzodiac.common.AdZodiacBrowser" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.AdZodiacActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.MraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.MraidVideoPlayerActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>
<activity android:name="com.adzodiac.mobileads.RewardedMraidActivity" android:configChanges="keyboardHidden|orientation|screenSize"/>

<meta-data android:name="com.google.android.gms.version"
        android:value="@integer/google_play_services_version" />
```

### 恭喜
你已經完成整合AdZodiac應用程式介面於你的應用程式的設定。現在，你可以開始藉由下面所列的簡單指令來在你的應用程式展示廣告賺錢。

* [橫幅廣告](./adzodiac-banner-document.html)  
* [過場全螢幕廣告](./adzodiac-interstitial-document.html)
* [靜態原生廣告](./adzodiac-static-native-document.html)
* [推薦列表廣告](./adzodiac-recommendation-document.html)

對於每個廣告類型，你可以選擇性地在下載廣告時使用特定的關鍵字，這將有助於你瞄準你的廣告客戶族群。

* [關鍵字參數](./adzodiac-keyword-parameters.html)
