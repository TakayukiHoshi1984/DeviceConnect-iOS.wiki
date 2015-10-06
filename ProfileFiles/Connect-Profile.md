
## 目次
|API|機能概要|
|:--|:--|
|[WIFI Connect API](#connect_wifi_get)|スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。|
|[WIFI Connect API](#connect_wifi_put)|スマートデバイスのWIFI機能有効状態を有効に設定する。|
|[WIFI Connect API](#connect_wifi_delete)|スマートデバイスのWIFI機能有効状態を無効に設定する。|
|[WIFI Connect Status Change Event API](#connect_wifi_event)|スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Connect API](#connect_bluetooth_get)|スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。|
|[Bluetooth Connect API](#connect_bluetooth_put)|スマートデバイスのBluetooth機能有効状態を有効に設定する。|
|[Bluetooth Connect API](#connect_bluetooth_delete)|スマートデバイスのBluetooth機能有効状態を無効に設定する。|
|[Bluetooth Connect Status Change Event API](#connect_bluetooth_event)|スマートデバイスのBluetooth機能有効状態(ON/OFF)の変化通知を受領する。Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Discoverable Status API](#connect_bluetooth_discoverable_put)|スマートデバイスのBluetooth検索可能状態を有効に設定する。|
|[Bluetooth Discoverable Status API](#connect_bluetooth_discoverable_delete)|スマートデバイスのBluetooth検索可能状態を無効に設定する。|
|[NFC Connect API](#connect_nfc_get)|スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。|
|[NFC Connect API](#connect_nfc_put)|スマートデバイスのNFC機能有効状態を有効に設定する。|
|[NFC Connect API](#connect_nfc_delete)|スマートデバイスのNFC機能有効状態を無効に設定する。|
|[NFC Connect Status Change Event API](#connect_nfc_event)|スマートデバイスのNFC機能有効状態(ON/OFF)の変化通知を受領する。NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[BLE Connect API](#connect_ble_get)|スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。|
|[BLE Connect API](#connect_ble_put)|スマートデバイスのBLE機能有効状態を有効に設定する。|
|[BLE Connect API](#connect_ble_delete)|スマートデバイスのBLE機能有効状態を無効に設定する。|
|[BLE Connect Status Change Event API](#connect_ble_event)|スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|

## 機能概要
スマートデバイスとのネットワーク接続情報を提供するAPI

## 参考API
無し

## <a name="connect_wifi_get">WIFI Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|WIFI機能有効状態。<BR>ON : true<BR>OFF : false|

## <a name="connect_wifi_put">WIFI Connect API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_wifi_delete">WIFI Connect API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_wifi_event">WIFI Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。
	
### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>connect</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onwifichange</td>
  </tr>
  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">connectStatus</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>接続状態データ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>BOOL</td>
    <td>-</td>
    <td>WIFI機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>

## <a name="connect_bluetooth_get">BluetoothConnect API GET

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|Bluetooth機能有効状態<br>ON: true<br>OFF: false|


## <a name="connect_bluetooth_put">BluetoothConnect API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_bluetooth_delete">BluetoothConnect API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_bluetooth_event">Bluetooth Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)	|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。	
### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>connect</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onbluetoothchange</td>
  </tr>
  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">connectStatus</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>Bluetooth機能有効状態データ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>BOOL</td>
    <td>-</td>
    <td>Bluetooth機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>

## <a name="connect_bluetooth_discoverable_put">Bluetooth Discoverable API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|インターフェース名|interface|NSString*|-|bluetooth|
|取得対象属性|attribute|NSString*|-|discoverable|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="connect_bluetooth_discoverable_delete">Bluetooth Discoverable API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|インターフェース名|interface|NSString*|-|bluetooth|
|取得対象属性|attribute|NSString*|-|discoverable|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="connect_nfc_get">NFC Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|NFC機能有効状態。<br>ON : true<br>OFF : false|


## <a name="connect_nfc_put">NFC Connect API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="connect_nfc_delete">NFC Connect API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_nfc_event">NFC Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。	
### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>connect</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onnfcchange</td>
  </tr>
  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">connectStatus</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>NFC機能有効状態データ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>BOOL</td>
    <td>-</td>
    <td>NFC機能有効状態。<br>ON: true<br>OFF: false</td>
  </tr>
</table>


## <a name="connect_ble_get">BLE Connect API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|BLE機能有効状態。<br>ON : true<br>OFF : false|

## <a name="connect_ble_put">BLE Connect API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_ble_delete">BLE Connect API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connect|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="connect_ble_event">BLE Connect Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connect Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。
BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。


### メッセージ

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>connect</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onblechange</td>
  </tr>
  <tr>
    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">connectStatus</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>BLE機能有効状態データ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>BOOL</td>
    <td>-</td>
    <td>BLE機能有効状態。<br>ON: true<br>OFF: false</td>
  </tr>
</table>
