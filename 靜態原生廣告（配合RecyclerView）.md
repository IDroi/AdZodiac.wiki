# AdZodiac靜態原生廣告應用程式介面(配合RecyclerView)

靜態原生廣告的目的在於讓廣告可以無縫地與你應用程式的資料完美融合。靜態原生廣告應用程式介面提供一個叫做`AdZodiacRecyclerAdapter`的`RecyclerView.Adapter`類別，它能協助你整合靜態原生廣告至你原本的`RecyclerView`。使用這個類別，你不用花額外的時間維護廣告的資料結構，AdZodiac將會自動的插入與刪除廣告並調整你原本的`RecyclerView`。除此之外，你也可以新增與刪除本身的資料在你原本的`RecyclerView`，廣告本身會自己維護資料位置的一致性。

加入靜態原生廣告於你的應用程式只需要下面幾個步驟：

1. 定義你的`ViewBinder`從廣告內容創造圖層`View`
2. 下載靜態原生廣告於你的應用程式
3. 通知資料集已經改變

### 先決條件
在你整合AdZodiac靜態原生廣告於你的應用程式之前，你需要先完成[快速入門](./快速入門)內的指示完成創立AdZodiac帳號與**廣告單位識別碼**，並且整合AdZodiac應用程式介面到你的專案。

### 下載靜態原生廣告於你的應用程式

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
    <meta-data android:name="com.droi.sdk.application_id" 
            android:value="hlqvmbzhd36DxTYnACQUOYDPl2NZ30D4lQBfV2IZ" />
    ```

2. 定義你的`ViewBinder`並且註冊到`AdZodiacRecyclerAdapter`

    AdZodiac的廣告渲染器將會使用你的`ViewBinder`來渲染你的廣告內容，你必須在Activity `onCreate()` 或者 Fragment `onCreateView()`定義它。

    ```java
    // set up your original RecyclerView and originalAdapter
    originalAdapter = # Set up your adapter
    RecyclerView recyclerView = (RecyclerView) myView.findViewById(R.id.my_recycler_view);
    recyclerView.setLayoutManager(myLayoutManagaer);

    // set up AdZodiac recycler adapter
    AdZodiacRecyclerAdapter adZodiacRecyclerAdapter = new AdZodiacRecyclerAdapter(context, originalAdapter);
    ViewBinder viewBinder = new ViewBinder.Builder(R.layout.ad_content_item)
            .titleId(R.id.tv_title)
            .textId(R.id.tv_description)
            .mainImageId(R.id.iv_icon)
            .callToActionId(R.id.download)
            .starRatingId(R.id.rb_rating)
            .build();
    AdZodiacStaticNativeAdRenderer adZodiacStaticNativeAdRenderer = new AdZodiacStaticNativeAdRenderer(viewBinder);
    adZodiacRecyclerAdapter.registerAdRenderer(adZodiacStaticNativeAdRenderer);

    // bind AdZodiac adapter to your original RecyclerView
    recyclerView.setAdapter(adZodiacRecyclerAdapter);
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

    注意，你必須要註冊資料接收監聽器在`AdZodiacRecyclerAdapter`而非你原本的匹配器（Adapter），這樣資料才可以放在經過廣告調整過的位置在你的`RecyclerView`。若你沒有這樣做，你接收到的資料與廣告的資料位置將會無法與你設定的位置資訊一致。除此之外，如果你想要知道資料在你原本匹配器的位置，你可以使用`isAd(position)`和`AdZodiacRecyclerAdapter#getOriginalPosition`。

3. 下載靜態原生廣告於你的應用程式

    ```java
    adZodiacRecyclerAdapter.loadAds("YOUR_STATIC_NATIVE_AD_UNIT_ID");
    ```

範例程式：

```java
  private RecyclerView mRecyclerView;
  private AdZodiacRecyclerAdapter mAdZodiacAdAdapter;
  private static final String YOUR_STATIC_NATIVE_AD_UNIT_ID = "mNativeAdUnitId";

  @Override
  public void onCreate(Bundle savedInstanceState) {
      // 如同平常設定你原本的匹配器
      Adapter myAdapter;

      // 如同上述設定你的ViewBinder和AdZodiacStaticNativeAdRenderer
      ViewBinder viewBinder = new ViewBinder.Builder(R.layout.ad_content_item)
            .titleId(R.id.tv_title)
            .textId(R.id.tv_description)
            .mainImageId(R.id.iv_icon)
            .iconImageId(R.id.native_icon_image)
            .privacyInformationIconImageId(R.id.native_privacy_image)
            .callToActionId(R.id.download)
            .starRatingId(R.id.rb_rating)
            .build();

      // 把剛剛的ViewBinder設定到你的渲染器
      AdZodiacStaticNativeAdRenderer adZodiacStaticNativeAdRenderer = new AdZodiacStaticNativeAdRenderer(viewBinder);
      GooglePlayServicesAdRenderer googlePlayServicesAdRenderer = new GooglePlayServicesAdRenderer(viewBinder);

      // 設定AdZodiacRecyclerAdapter
      mAdZodiacAdAdapter = new AdZodiacRecyclerAdapter(this, myAdapter);
      mAdZodiacAdAdapter.registerAdRenderer(adZodiacStaticNativeAdRenderer);
      mAdZodiacAdAdapter.registerAdRenderer(googlePlayServicesAdRenderer);

      mRecyclerView.setAdapter(mAdZodiacAdAdapter);
  }

  @Override
  public void onResume() {
      // 設定你所要瞄準的廣告群眾
      KeywordParameters parameters = new KeywordParameters.Builder()
                .setRankingMethod(KeywordParameters.RankMethods.APP_BASED)  // 排序方法
                .setAge(KeywordParameters.Age.CHILDREN)                     // 廣告群眾特徵 (年齡)
                .setTime(KeywordParameters.Time.AFTERNOON)                  // 廣告群眾特徵 (性別)
                .setGender(KeywordParameters.Gender.FEMALE_LIKE)            // 廣告群眾特徵 (時間)
                .setAppCategory(KeywordParameters.AppCategories.BOOKS)      // 推薦類別
                .build();

      // 當使用者回到你的應用程式，則開始下載廣告
      mAdZodiacAdAdapter.loadAds(YOUR_STATIC_NATIVE_AD_UNIT_ID, parameters);
      super.onResume();
  }
```

### 通知資料集已經改變

當你增加或刪除資料在你**原本的**RecyclerView，你需要從你的匹配器呼叫

```java
notifyItemInserted(position);
notifyItemRemoved(position);
notifyItemsInserted(position, count);
notifyItemsRemoved(position, count);
```

通知`AdZodiacRecyclerView`來規劃排版。如果再新增或刪除資料時你選擇呼叫`notifyDataSetChanged()`，那麽廣告的位置將不會根據資料調整位置。