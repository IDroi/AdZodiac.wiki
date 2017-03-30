# 關鍵字參數
AdZodiac應用程式介面提供三種機制與關鍵字幫助你瞄準你的廣告群眾。

* [排序方法](./adzodiac-keyword-parameters.html#ranking-methods)
* [群眾特徵](./adzodiac-keyword-parameters.html#audience-properties)
* [推薦類別](./adzodiac-keyword-parameters.html#recommendation-categories)

範例程式：
```java
// 設定你所要瞄準的廣告群眾
KeywordParameters parameters = new KeywordParameters.Builder()
        .setRankingMethod(KeywordParameters.RankMethods.APP_BASED)  // 排序方法
        .setAge(KeywordParameters.Age.CHILDREN)                     // 廣告群眾特徵 (年齡)
        .setTime(KeywordParameters.Time.AFTERNOON)                  // 廣告群眾特徵 (性別)
        .setGender(KeywordParameters.Gender.FEMALE_LIKE)            // 廣告群眾特徵 (時間)
        .setAppCategory(KeywordParameters.AppCategories.BOOKS)      // 推薦類別
        .build();
```

### 排序方法
  
| 參數            | 描述                              |
|----------------|-----------------------------------|
| USER_BASED     | Based on user's preferences       |
| APP_BASED      | Based on application's properties |
| USER_APP_BASED | Combine above two conditions      |
| REVENUE_BASED  | Based on revenue provided         |
  
### 群眾特徵
  
#### 年齡
  
| 參數            | 描述         |
|----------------|--------------|
| CHILDREN       | 5~12         |
| EARLY_CHILDREN | 5-           |
| MID_CHILDREN   | 6~8          |
| OLD_CHILDREN   | 9~12         |
| TEENAGER       | 13~19        |
| YOUNG_ADULT    | 20~39        |
| MID_ADULT      | 40~59        |
| OLD_ADULT      | 60+          |
  
#### 性別
  
| 參數         | 描述         |
|-------------|--------------|
| MALE_LIKE   |              |
| FEMALE_LIKE |              |
| UNKNOWN     |              |
  
#### 時間
  
| 參數          | 描述          |
|---------------|--------------|
| MIDNIGHT      | 00:00~05:59  |
| EARLY_MORNING | 06:00~8:59   |
| MORNING       | 9:00~11:59   |
| NOON          | 12:00~14:59  |
| AFTERNOON     | 15:00~17:59  |
| EVENING       | 18:00~20:59  |
| NIGHT         | 21:00~23:59  |
  

### 推薦類別
  
| 種類          | 類別                             |
|--------------|----------------------------------|
| Applications | BOOKS_AND_REFERENCE              |
|              | BOOKS                            |
|              | REFERENCE                        |
|              | BUSINESS                         |
|              | COMICS                           |
|              | COMMUNICATION                    |
|              | EDUCATION                        |
|              | ENTERTAINMENT                    |
|              | MEDIA_AND_VIDEO                  |
|              | MUSIC_AND_AUDIO                  |
|              | FINANCE                          |
|              | HEALTH_AND_FITNESS               |
|              | FOOD_AND_DRINK                   |
|              | MEDICAL                          |
|              | LIFESTYLE_AND_HOBBIES            |
|              | ART_AND_DESIGN                   |
|              | AUTO_AND_VEHICLES                |
|              | BEAUTY                           |
|              | HOUSE_AND_HOME                   |
|              | PHOTOGRAPHY                      |
|              | SHOPPING                         |
|              | NEWS_AND_MAGAZINE                |
|              | NEWS                             |
|              | MAGAZINE                         |
|              | PERSONALIZATION                  |
|              | SOCIAL                           |
|              | DATING                           |
|              | SPORTS                           |
|              | TOOLS                            |
|              | MAPS_AND_NAVIGATION              |
|              | PRODUCTIVITY                     |
|              | EVENTS                           |
| Games        | GAME_ACTION                      |
|              | GAME_ARCADE                      |
|              | GAME_ADVENTURE                   |
|              | GAME_BRAIN_AND_PUZZLE            |
|              | GAME_BOARD                       |
|              | GAME_PUZZLE                      |
|              | GAME_WORD                        |
|              | GAME_CARDS_AND_CASINO            |
|              | GAME_CARDS                       |
|              | GAME_CASINO                      |
|              | GAME_DICE                        |
|              | GAME_CASUAL                      |
| Family       | FAMILY_GAME_ACTION_AND_ADVENTURE |
|              | FAMILY_GAME_BRAIN_GAMES          |
|              | FAMILY_GAME_PRETEND_PLAY         |
|              | FAMILY_CREATIVITY                |
|              | FAMILY_EDUCATION                 |
|              | FAMILY_MUSIC_AND_VIDEO           |
|              | FAMILY_PARENTING_AND_BABY        |
|              | FAMILY_EARLY_CHILDREN            |
|              | FAMILY_MID_CHILDREN              |
|              | FAMILY_OLD_CHILDREN              |
