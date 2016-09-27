
## 目次
|API|機能概要|
|:--|:--|
|[Atmospheric Pressure Get API](#atmospheric_pressure_get)|気圧を取得します。|

## 機能概要
気圧の値を取得する機能を提供するAPI。

## 参考API
なし

## <a name="atmospheric_pressure_get">Atmospheric Pressure Get API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Atmospheric Pressure Get API|2.0.0|同期I/F|

### 概要
スマートデバイスの気圧情報を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|atmosphericPressure|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|気圧|atmosphericPressure|NSString*|-|気圧<br>単位: ヘクトパスカル(hPa)|
|タイムスタンプ|timeStamp|NSumber|-|気圧を計測した時間|
|タイムスタンプ文字列|timeStampString|NString*|-|タイムスタンプを「YYYYMMDDHHMMSS.sss+/- HHMM」の形式で返す。|
