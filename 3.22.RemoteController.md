
## 目次
|API|機能概要|
|:--|:--|
|[RemoteController Get API](#remote_get)|スマートデバイスが保持する赤外線などの信号を取得する。|
|[RemoteController Send API](#remote_send)|スマートデバイスに対して赤外線などの信号送信依頼を送る。|

## 機能概要
スマートデバイスが保持する赤外線などの信号の送受信機能を提供するAPI。

## 参考API
なし

## <a name="remote_get">RemoteController Get API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|RemoteController Get API|2.0.0|同期I/F|

### 概要
スマートデバイスが保持する赤外線などの信号を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|remote_controller|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|メッセージ(赤外線など）|message|NSString*|赤外線などの信号。|


## <a name="remote_send">RemoteController Send API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|RemoteController Send API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して赤外線などの信号送信依頼を送る。

### リクエスト

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|remote_controller|
|メッセージ(赤外線など)|message|NSString*|-|赤外線などの信号。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

