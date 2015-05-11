
## 目次
|API|機能概要|
|:--|:--|
|[Drive Controller Move API](#move)|指定された方向に移動を開始する。|
|[Drive Controller Stop API](#stop)|移動停止命令を送る。|
|[Drive Controller Rotate API](#rotate)|指定された向きに回転を開始する。|


### 機能概要
スマートデバイスの駆動処理を提供するAPI。

### 参考API
なし


## <a name="move">Drive Controller Move API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Move API|2.0.0|同期I/F|

### 概要
スマートデバイスを指定された方向に移動開始する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|drive_controller|
|取得対象属性|attribute|NSString*|-|move|
|角度|angle|int|-|デバイスの方向(degree)<br>0~360|
|速度|speed|double|-|デバイスの動く速度<br>0.0~1.0|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="stop">Drive Controller Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに移動停止命令を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|drive_controller|
|取得対象属性|attribute|NSString*|-|stop|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="rotate">Drive Controller Rotate API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Rotate API|2.0.0|同期I/F|

### 概要
スマートデバイスを指定された向きに回転を開始する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|drive_controller|
|取得対象属性|attribute|NSString*|-|rotate|
|角度|angle|int|-|デバイスの方向(degree)<br>0~360|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

