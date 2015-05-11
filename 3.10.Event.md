
## 目次
|API|機能概要|
|:--|:--|
|[Event API](#event)|各Device Connect iOS Message APIのイベントで使用されるフレームワークを定義する。|
|[Event Register API](#event_register)|Device Connect iOS Message APIの各イベントのコールバックをDevice Connect Managerに登録する。|
|[Event Unregister API](#event_unregister)|Device Connect iOS Message APIの各イベントのコールバックをDevice Connect Managerから解除する。|

## 機能概要
各Device Connect iOS Message APIに存在するイベントAPIで使用されるフレームワークを定義する。
本APIはイベント系APIの共通機能を定義する抽象APIである。プロファイル・インターフェース・アトリビュート・メッセージなどの各API固有パラメータの値は、そのAPIのシートを参照すること。

## 参考API
なし

## <a name="event">Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Device Connect iOS Message APIのイベントAPIの基底となるフレームワーク。
種別が非同期I/F(イベントI/F)になっているすべてのAPI基底になっているために、ここに記載されているパラメータは派生したすべてのイベントAPIが持つ事になる。
また、各イベントAPIでは、個別に異なるパラメータを持つために、メッセージというオブジェクトに各イベントの固有のパラメータを格納することとする。
固有のパラメータは派生した各イベントAPIのシートを参照すること。

### メッセージ
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|プロファイル|profile|NSString*|-|プロファイル名|
|インターフェース|interface|NSString*|-|インターフェース名|
|アトリビュート|attribute|NSString*|-|アトリビュート名|
|セッションID|sessionKey|NSString*|-|イベントセッションID|
|メッセージ|-|Object|-|メッセージには各Device Connect iOS Message APIのイベントAPIで定義されたオブジェクト名が物理名として用意される。例えば、バッテリーのイベントであれば、ここにはbatteryというオブジェクト(DConnectMessage*)が入る。|

## <a name="event_register">Event Register API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Event Register API|2.0.0|同期I/F|

### 概要
Device Connect iOS Message APIの各イベントのコールバックをDevice Connect Managerに登録する。
各イベントのコールバックをDevice Connect Managerに登録するには、種別が非同期I/F(イベントI/F)となっているAPIのイベント名に対してPUT操作を行うこととする。
Messageで指定したイベントのコールバックが登録されることで、登録先のDevice Connect Managerから登録元のイベントプラグインもしくは周辺機器へのイベント配送を開始する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|API名|
|プロファイル|profile|NSString*|-|プロファイル名|
|インターフェース|interface|NSString*|○|インターフェース名|
|アトリビュート|attribute|NSString*|-|アトリビュート名|
|セッションID|sessionKey|NSString*|-|イベントセッションID|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="event_unregister">Event Unregister API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Event Unregister API|2.0.0|同期I/F|

### 概要
Device Connect iOS Message APIの各イベントのコールバックをDevice Connect Managerから解除する。
各イベントのコールバックをDevice Connect Managerに解除するには、種別が非同期I/F(イベントI/F)となっているAPIのイベント名に対してDELETE操作を行うこととする。
Messageで指定したイベントのコールバックが解除されることで、登録先のDevice Connect Managerから登録元のイベントプラグインもしくは周辺機器へのイベント配送を停止する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|API名|
|プロファイル|profile|NSString*|-|各プロファイル名|
|インターフェース|interface|NSString*|○|インターフェース名|
|アトリビュート|attribute|NSString*|-|アトリビュート名|
|セッションID|sessionKey|NSString*|-|イベントセッションID|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
