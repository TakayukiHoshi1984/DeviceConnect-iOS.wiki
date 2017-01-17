
## 目次
|API|機能概要|
|:--|:--|
|[PowerMeter Get Power State API](#powermeter_get_power_state)|スマートデバイスの電源状態を取得する。|
|[PowerMeter Power On API](#powermeter_power_on)|スマートデバイスの電源を付ける。|
|[PowerMeter Power Off API](#powermeter_power_off)|スマートデバイスの電源を消す。|
|[PowerMeter Get Integrated Power Value API](#powermeter_get_integrated_power_value)|スマートデバイスが計測した積算電力量を取得する。|
|[PowerMeter Get Instantaneous Power Value API](#powermeter_get_instantaneous_power_value)|スマートデバイスが計測した瞬間電力量を取得する。|

## 機能概要
スマートデバイスが計測した電力を取得する機能を提供するAPI。

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="powermeter_get_power_state">PowerMeter Get Power State API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Power State API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|powermeter|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|電源状態|powerstate|NSString*|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="powermeter_power_on">PowerMeter Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|powermeter|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="powermeter_power_off">PowerMeter Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|powermeter|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="powermeter_get_integrated_power_value">PowerMeter Get Integrated Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Integrated Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した積算電力量を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|powermeter|
|取得対象属性|attribute|NSString*|-|integratedpowervalue|
|取得日付|date|NSString*|○|RFC 3339 例: "2014-01-01T00:00:00+0900"|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|積算電力量|integratedpowervalue|DConnectArray*|-|サイズが24のdoubleの配列。各値は積算電力量を表す実数。単位はWh。時間順に格納されているため、最初の要素は24時間前のもの。<br>たとえば2015-08-24T15:14:00+0900と指定すると、<br> 0 : 2015-08-23T15:00 ~ 15:59<br>:<br>23 :2015-08-24T14:00 ~ 14:59<br>各要素の値は上記の各時間帯に対応する。|

## <a name="powermeter_get_instantaneous_power_value">PowerMeter Get Instantaneous Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Instantaneous Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した瞬間電力量を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|powermeter|
|取得対象属性|attribute|NSString*|-|instantaneouspowervalue|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|瞬間電力量|instantaneouspowervalue|double|-|瞬間電力量を表す実数。単位は1W。|
