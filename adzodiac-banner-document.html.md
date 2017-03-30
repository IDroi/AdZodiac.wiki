# AdZodiac橫幅廣告應用程式介面
我們提供四種維度種類（寬*高）的橫幅廣告，你可以任意地挑選適合於你應用程式的種類。通常，橫幅廣告會放置於螢幕的上方或下方並且週期性更新，你只需要確認你展示的區域合適下列的種類。

1. 極直立式（5 * 32）
2. 直立式（9 * 16）
3. 橫式（16 * 9）
4. 極橫式（32 * 5）

加入橫幅廣告於你的應用程式只需要下面幾個步驟：

1. 下載橫幅廣告於你的應用程式
2. 設定回調方法來處理事件

### 先決條件
在你整合AdZodiac橫幅廣告於你的應用程式之前，你需要先完成[快速入門](./adzodiac-getting-started.html)內的指示完成創立AdZodiac帳號與**廣告單位識別碼**，並且整合AdZodiac應用程式介面到你的專案。

### 下載橫幅廣告於你的應用程式

1. 檢查你的安卓應用程式的Manifest

    需要更新你的`AndroidManifest.xml`裡的 **Permission** 和 **Activity** 來整合AdZodiac應用程式介面進你的應用程式。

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

2. 定義橫幅廣告的排版XML
    
    期望的維度（`layout_width` * `layout_height`）需要等同於你在創造廣告單位時所選擇的維度。

    ```xml
    <com.adzodiac.mobileads.AdZodiacView
                android:id="@+id/ad_banner_view"
                android:layout_width="fill_parent"
                android:layout_height="50dp"
                android:layout_gravity="bottom" />
    ```

3. 下載橫幅廣告到你的圖層

    現在，你必須在Activity內的`onCreate()`或者Fragment內的`onCreateView`裡創造一個圖層`AdZodiacView`實例，並且下載橫幅廣告來填充你的圖層`AdZodiacView`。
    接著你必須要讓你的圖層綁定XML資源並且設定其廣告單位識別碼。
    之後，你就可以簡單的呼叫`loadAd()`來下載並展現橫幅廣告。

    ```java
    private AdZodiacView adZodiacView;
    adZodiacView = (AdZodiacView) findViewById(R.id.ad_banner_view);
    adZodiacView.setAdUnitId("YOUR_BANNER_AD_UNIT_ID_HERE");
    adZodiacView.loadAd();
    ```

    當你的Activity或者Fragment被摧毀時，你也需要同時摧毀`AdZodiacView`：

    ```java
    adZodiacView.destroy();
    ```

### 設定回調方法來處理事件
`BannerAdListener`提供一個內含多種回到方法的介面讓你能追蹤廣告生命週期與處理事件。

`BannerAdListener`包含以下方法：

```java
public interface BannerAdListener {
    public void onBannerLoaded(AdZodiacView banner);
    public void onBannerFailed(AdZodiacView banner, AdZodiacErrorCode errorCode);
    public void onBannerClicked(AdZodiacView banner);
    public void onBannerExpanded(AdZodiacView banner);
    public void onBannerCollapsed(AdZodiacView banner);
}
```

範例程式：

```java
import static com.adzodiac.mobileads.AdZodiacView.BannerAdListener;

public class DemoActivity extends Activity implements BannerAdListener {

    @Override
    public void onBannerClicked(AdZodiacView banner){
        Toast.makeText(getApplicationContext(), 
            "User has clicked this banner ad.", Toast.LENGTH_SHORT).show();
    }

    // ... other BannerAdListener listeners
}
```

別忘記把Activity或者Fragment的實例傳到AdZodiacView `adZodiacView`物件。
```java
adZodiacView.setBannerAdListener(this);
```