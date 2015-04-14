
## 目次
|API|機能概要|
|:--|:--|
|[Volume Settings API GET](#settings_volume_get)|スマートデバイスの音量を取得する。|
|[Volume Settings API PUT](#settings_volume_put)|スマートデバイスの音量の設定依頼を送る。|
|[Date Settings API GET](#settings_date_get)|スマートデバイスの日時を取得する。|
|[Date Settings API PUT](#settings_date_put)|スマートデバイスの日時の設定依頼を送る。|
|[Display Light Settings API GET](#settings_light_get)|スマートデバイスのライト明度を取得する。|
|[Display Light Settings API PUT](#settings_light_put)|スマートデバイスのライト明度の設定依頼を送る。|
|[Display Sleep Settings API GET](#settings_sleep_get)|スマートデバイスの画面消灯設定を取得する。|
|[Display Sleep Settings API PUT](#settings_sleep_put)|スマートデバイスの画面消灯設定依頼を送る。|

## 機能概要
スマートデバイスの各種設定状態の取得および設定機能を提供するAPI。

## 参考API
無し

## <a name="settings_volume_get">Volume Settings API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Volume Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの音量を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|
|種別|kind|int|-|1=アラーム<br>2=通話音<br>3=電話着信音<br>4=メール着信音<br>5=メディアプレイヤーの音量<br>6=その他SNS等の着信音|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|level|double|-|音量を割合で示す 範囲 (0.0 <= level <= 1.0)|


## <a name="settings_volume_put">Volume Settings API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Volume Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの音量設定依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|
|種別|kind|int|-|1=アラーム<br>2=通話音<br>3=電話着信音<br>4=メール着信音<br>5=メディアプレイヤーの音量<br>6=その他SNS等の着信音|
|音量|level|double|-|音量を割合で示す 範囲 (0.0 <= level <= 1.0)|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="settings_date_get">Date Settings API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Date Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの日時を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|	
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|date|NSString*|-|RFC 3339 例: "2014-01-01T00:00:00+0900"|


## <a name="settings_date_put">Date Settings API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Date Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの日時の設定依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|
|日時|date|NSString*|-|RFC 3339 例: "2014-01-01T00:00:00+0900"|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|0:正常応答<br>0以外:異常応答|

## <a name="settings_light_get">Display Light Settings API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Display Light Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスのライト明度を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|level|double|-|ライト明度を割合で示す 範囲 (0.0 <= level <= 1.0)|



## <a name="settings_light_put">Display Light Settings API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Display Light Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスのライト明度の設定依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|
|属性値|level|double|-|ライト明度を割合で示す 範囲 (0.0 <= level <= 1.0)|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="settings_sleep_get">Display Sleep Settings API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Display Sleep Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの画面消灯設定を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|time|int|-|消灯するまでの時間 (ミリ秒)|


## <a name="settings_sleep_put">Display Sleep Settings API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Display Sleep Settings API|2.0.0|同期I/F|

### 概要
スマートデバイスの画面消灯設定依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|settings|
|インターフェース名|interface|NSString*|-|sound|
|取得対象属性|attribute|NSString*|-|volume|
|設定値|time|int|-|消灯するまでの時間 (ミリ秒)|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

