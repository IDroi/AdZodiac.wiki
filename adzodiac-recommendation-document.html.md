# AdZodiac推薦列表廣告應用程式介面

推薦列表廣告應用程式介面提供你得到某個特定類別廣告的認列圖層，此種類廣告適合在應用程式商店內。舉例來說，你如果正在開發販賣體育用品的應用程式，那你就可以考慮下載運動類型應用程式廣告（例如：跑步計步器）。你可以使用`AdZodiacRecommendation`物件以及相關的回調方法來下載廣告並且展示在你的應用程式。

加入推薦列表廣告於你的應用程式只需要下面幾個步驟：

1. 定義你的`ViewBinder`從廣告內容創造圖層`View`
2. 下載廣告陣列於你的應用程式
3. 設定回調方法來處理事件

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

2. 定義你的`ViewBinder`從廣告內容創造圖層`View`

    AdZodiac的廣告渲染器將會使用你的`ViewBinder`來渲染你的廣告內容，你必須在Activity `onCreate()` 或者 Fragment `onCreateView()`定義它。

    ```java
    ViewBinder viewBinder = new ViewBinder.Builder(R.layout.ad_content_item)
                .titleId(R.id.tv_title)
                .textId(R.id.tv_description)
                .mainImageId(R.id.iv_icon)
                .callToActionId(R.id.download)
                .starRatingId(R.id.rb_rating)
                .build();
    ```

    在你的`ad_content_item.xml`:

    ```xml
    <ImageView
        android:id="@+id/iv_icon"
        android:layout_width="60dp"
        android:layout_height="60dp"/>

    <TextView
        android:id="@+id/tv_title"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>

    <RatingBar
        android:id="@+id/rb_rating"
        style="@style/Widget.AppCompat.RatingBar.Small"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:isIndicator="true"
        android:maxHeight="16dp"
        android:minHeight="16dp"
        android:numStars="5"
        android:rating="0" />

    // other layout components ...
    ```

3. 下載廣告陣列於你的應用程式

    在Activity `onCreate()` 或者 Fragment `onCreateView()`：

    ```java
    AdZodiacStaticNativeAdRenderer renderer = new AdZodiacStaticNativeAdRenderer(viewBinder);
    mRecommendation = new AdZodiacRecommendation(getContext(), "YOUR_RECOMMENDATION_LIST_AD_UNIT_ID_HERE");
    mRecommendation.registerAdRenderer(renderer);
    mRecommendation.setRecommendAdListener(this);
    mRecommendation.load(COUNT_OF_ADS);
    ```

### 設定回調方法來處理事件
`RecommendationAdListener`提供一個內含多種回到方法的介面讓你能追蹤廣告生命週期與處理事件。

`RecommendationAdListener`包含以下方法：

```java
public interface BannerAdListener {
    void onRecommendLoaded(RecommendationList list);
    void onRecommendFailed(NativeErrorCode errorCode);
}
```

範例程式：

```java
import com.adzodiac.nativeads.RecommendAdListener;

public class DemoActivity extends Activity implements RecommendAdListener {

    // ... new a ViewGroup in the Activity `onCreate()` or Fragment `onCreateView()`
    private LinearLayout mLinearLayout;

    @Override
    public void onRecommendLoaded(RecommendationList list) {
        // The recommendation list has been loaded.
        // Then, you can use your ViewGroup to add these view in list.get.
        for(int i = 0; i < recommendationList.size(); i++){
            mLinearLayout.addView(recommendationList.get(i), i);
        }
    }

    @Override
    public void onRecommendFailed(NativeErrorCode errorCode) {
        // The recommendation list has failed to load.
        // Check NativeErrorCode for additional information.
        // It is a good place for you to reload recommendation list if it is a temporary failure.
    }
}
```

別忘記把Activity或者Fragment的實例傳到AdZodiacRecommendation `mRecommendation`物件。
```java
mRecommendation.setRecommendAdListener(this);
```

