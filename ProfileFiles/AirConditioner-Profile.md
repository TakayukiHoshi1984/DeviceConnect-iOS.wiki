
## 目次
|API|機能概要|
|:--|:--|
|[AirConditioner Get Power Status API](#airconditioner_get_power_status)|スマートデバイスの電源状態を取得する。|
|[AirConditioner Power On API](#airconditioner_power_on)|スマートデバイスの電源を付ける。|
|[AirConditioner Power Off API](#airconditioner_power_off)|スマートデバイスの電源を消す。|
|[AirConditioner Get Operation Power Saving API](#airconditioner_get_operation_power_saving)|スマートデバイスの節電動作設定を取得する。|
|[AirConditioner Set Operation Power Saving API](#airconditioner_set_operation_power_saving)|スマートデバイスの節電動作設定を設定する。|
|[AirConditioner Get Operation Mode Setting API](#airconditioner_get_operation_mode_setting)|スマートデバイスの運転モード設定を取得する。|
|[AirConditioner Set Operation Mode Setting API](#airconditioner_set_operation_mode_setting)|スマートデバイスの運転モード設定を設定する。|
|[AirConditioner Get Room Temperature API](#airconditioner_get_room_temperature)|スマートデバイスの室温計測値を取得する。|
|[AirConditioner Get Temperature Value API](#airconditioner_get_temperature_value)|スマートデバイスの温度設定値を取得する。|
|[AirConditioner Set Temperature Value API](#airconditioner_set_temperature_value)|スマートデバイスの温度設定値を設定する。|
|[AirConditioner Get Air Flow Value API](#airconditioner_get_air_flow_value)|スマートデバイスの風量設定値を取得する。|
|[AirConditioner Set Air Flow Value API](#airconditioner_set_air_flow_value)|スマートデバイスの風量設定値を設定する。|
|[AirConditioner Get ECHONET Lite Property API](#airconditioner_get_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。（必須プロパティのみ）|
|[AirConditioner Set ECHONET Lite Property API](#airconditioner_set_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。（必須プロパティのみ）|

## 機能概要
スマートデバイスが持つエアーコンディショナー機器を操作する機能を提供するAPI。

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="airconditioner_get_power_status">AirConditioner Get Power Status API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Power Status API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|電源状態|powerstate|NSString*|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="airconditioner_power_on">AirConditioner Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_power_off">AirConditioner Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_operation_power_saving">AirConditioner Get Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|operationpowersaving|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|節電動作設定|operationpowersaving|NSString*|-|PowerSaving：節電動作中<br>Normal：通常動作中<br>Unknown：不明|

## <a name="airconditioner_set_operation_power_saving">AirConditioner Set Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|operationpowersaving|
|節電動作設定|operationpowersaving|NSString*|-|PowerSaving：節電動作中<br>Normal：通常動作中|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_operation_mode_setting">AirConditioner Get Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|operationmodesetting|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|運転モード設定|operationmodesetting|NSString*|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

## <a name="airconditioner_set_operation_mode_setting">AirConditioner Set Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を設定する

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|operationmodesetting|
|運転モード設定|operationmodesetting|NSString*|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_room_temperature">AirConditioner Get Room Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Room Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの室温計測値を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|roomtemperature|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|室内温度計測値|roomtemperature|double|-|-127〜125 (℃)|

## <a name="airconditioner_get_temperature_value">AirConditioner Get Temperature Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Temperature Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|temperaturevalue|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|温度設定値|temperaturevalue|double|-|0〜50 (℃)|

## <a name="airconditioner_set_temperature_value">AirConditioner Set Temperature Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Temperature Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|temperaturevalue|
|温度設定値|temperaturevalue|double|-|0〜50 (℃)|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_air_flow_value">AirConditioner Get Air Flow Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Air Flow Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|airflowvalue|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|風量設定値|airflowvalue|double|-|0.0〜1.0|
|風量自動モード設定|airflowauto|boolean|-|“true” : 自動モード有効<br>“false” : 自動モード無効|

## <a name="airconditioner_set_air_flow_value">AirConditioner Set Air Flow Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Air Flow Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|airflowvalue|
|風量設定値|airflowvalue|double|○(注1)|0.0〜1.0|
|風量自動モード設定|airflowauto|boolean|○(注2)|“true” : 自動モード有効<br>“false” : 自動モード無効|
※(注1) 風量自動モード設定を"true"設定した時のみ省略可。<br>
※(注2) 省略時及びfalse設定時は、「風量設定値」が反映される。

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_echonet_lite_property">AirConditioner Get ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get ECHONET Lite  Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|enlproperty|
|取得プロパティのEPC|epc|NSString*|-|取得するプロパティのEPCをカンマ区切りで列挙。10進または16進(0xXX)の値|

### レスポンス

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>

    <td>プロパティ</td>
    <td colspan="2" text-align="center">properties</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>プロパティを格納する配列</td>
  </tr>
  <tr>

    <td>EPC</td>
    <td rowspan=2></td>
    <td >epc</td>
    <td>NSString*</td>
    <td>-</td>
    <td>EPC</td>
  </tr>
  <tr>

    <td>設定値</td>
    <td >value</td>
    <td>NSString*</td>
    <td>-</td>
    <td>設定内容</td>
  </tr>
</table>

## <a name="airconditioner_set_echonet_lite_property">AirConditioner Set ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set ECHONET Lite Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|airconditioner|
|取得対象属性|attribute|NSString*|-|enlproperty|
|EPC|epc|NSString*|-|EPC|
|設定値|value|NSString*|-|設定内容|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
