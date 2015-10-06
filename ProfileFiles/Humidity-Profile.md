## 目次
|API|機能概要|
|:--|:--|
|[Humidity API](#humidity)|スマートデバイスが計測した湿度を取得する。|

## 機能概要
スマートデバイスが計測した湿度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="humidity">Humidity API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Humidity API|2.0.0|同期I/F|

### 概要
スマートデバイスの湿度を取得する機能を提供する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humidity|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|湿度|humidity|double|-|湿度センサーが検知した湿度を通知する。0.0 ~ 1.0で単位は100%。|
