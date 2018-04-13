# AdZodiac廣告要求設定

AdZodiac提供以下的廣告要求設定，讓開發者可以調整自己所喜好的廣告應用程式介面內部機制。

範例程式：

```java

// 設定你想要的廣告要求選擇
AdZodiacAdOptions options = new AdZodiacAdOptions.Builder()
                .setConfigurationReadFromCacheFirst(true)
                .build();
AdZodiacRecyclerAdapter mRecyclerAdapter =
                new AdZodiacRecyclerAdapter(getActivity(), originalAdapter);
mRecyclerAdapter.setAdZodiacAdOptions(options);
```

* setConfigurationReadFromCacheFirst(boolean):

    在開始下載廣告之前，內部會先跟伺服器要求預先載入的設定資料，若此項選擇設定為True，則廣告要求下載之前會以快取備份為準，不會重新跟伺服器載入設定資料，進而加快下載廣告速度。不過要注意的是，若此選擇為True，則在網頁設定的廣告來源範圍不會即時的同步客戶端的手機內部。
