
## 目次
|API|機能概要|
|:--|:--|
|[Notification API POST](#notification_post)|スマートデバイスにノーティフィケーションを表示する。|
|[Notification API DELETE](#notification_delete)|スマートデバイスのノーティフィケーションを消去する。|
|[Notification Click Event API](#notification_click)|スマートデバイスのノーティフィケーションクリックイベントを受領する。|
|[Notification Show Event API](#notification_show)|スマートデバイスのノーティフィケーション表示イベントを受領する。|
|[Notification Close Event API](#notification_close)|スマートデバイスのノーティフィケーション消去イベントを受領する。|
|[Notification Error Event API](#notification_error)|スマートデバイスのノーティフィケーションエラーイベントを受領する。|

## 機能概要
スマートデバイスのノーティフィケーションを操作する機能。

## 参考API
http://www.w3.org/TR/2013/WD-notifications-20130912/

## <a name="notification_post">Notification API POST
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification API|2.0.0|同期I/F|

### 概要
スマートデバイスにノーティフィケーションの表示要求をする。
ノーティフィケーションの表示要求の到達成否を応答として返却し、ノーティフィケーションの表示完了を待って応答をするわけではない。
ノーティフィケーションの表示方法は表示要求を受けたスマートデバイスに依存する。	
### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|	
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|notification|
|取得対象属性|attribute|NSString*|-|notify|	
|属性値|type|int|-|通知のタイプを識別する。<br>0: 音声通話着信<br>1: メール着信<br>2: SMS着信<br>3: イベント|
|属性値|dir|NSString*|○|メッセージの文字の向き。<br>auto: 自動<br>rtl: 右から左<br>ltr: 左から右|
|属性値|lang|NSString*|○|メッセージの言語。 ref. BCP47|
|属性値|body|NSString*|○|通知メッセージ。|
|属性値|tag|NSString*|○|任意タグ文字列 カンマ(,)区切りで任意個数指定。|
|属性値|uri|NSString*|○|アイコンファイルのURI。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|notificationId|NSString*|○|ユニークな文字列。|

## <a name="notification_delete">Notification API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification API|2.0.0|同期I/F|

### 概要
スマートデバイスにノーティフィケーションの消去要求をする。
ノーティフィケーションの消去要求の到達成否を応答として返却し、ノーティフィケーションの消去完了を待って応答をするわけではない。	
### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|notification|
|取得対象属性|attribute|NSString*|-|notify|	
|属性値|notificationId|NSString*|-|ユニークな文字列。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="notification_click">Notification Click Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification Click Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのノーティフィケーションがクリックされたことを通知する。
スマートデバイスでノーティフィケーションがクリック(タップ)された時にイベントが発行される。

### メッセージ
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|notification|
|コールバック名|attribute|NSString*|-|onclick|
|属性値|notificationId|NSString*|-|ノーティフィケーションID。|


## <a name="notification_show">Notification Show Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification Show Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのノーティフィケーションが表示されたことを通知する。
スマートデバイスでノーティフィケーションが表示された時にイベントが発行される。

### メッセージ
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|notification|
|コールバック名|attribute|NSString*|-|onshow|
|属性値|notificationId|NSString*|-|ノーティフィケーションID。|

## <a name="notification_close">Notification Close Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification Close Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのノーティフィケーションが消去されたことを通知する。
ユーザ操作による消去、プログラムからの消去要求による消去のいずれのイベントでもイベントは発行される。

### メッセージ
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|notification|
|コールバック名|attribute|NSString*|-|onclose|
|属性値|notificationId|NSString*|-|ノーティフィケーションID。|


## <a name="notification_error">Notification Error Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Notification Error Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのノーティフィケーション操作でエラーが発生したことを通知する。
スマートデバイスでノーティフィケーション操作でエラーが発生した時にイベントが発行される。
表示要求に対する表示失敗のエラー、非表示要求に対する消去失敗のエラーなどが通知される。

### メッセージ
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|notification|
|コールバック名|attribute|NSString*|-|onerror|
|属性値|notificationId|NSString*|-|ノーティフィケーションID。|


