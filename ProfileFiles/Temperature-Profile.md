## 目次
|API|機能概要|
|:--|:--|
|[Temperature API](#temperature)|温度を取得する。|

## 機能概要
スマートデバイスが計測した温度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="temperature">Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度を取得する機能を提供する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|temperature|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|温度|tempareture|double|-|温度センサーが検知した室温の温度を通知する。|
|タイプ|type|int|-|摂氏か華氏かのType<br>1:摂氏<br>2:華氏|
