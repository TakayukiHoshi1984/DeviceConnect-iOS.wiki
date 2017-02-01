
## 目次
|API|機能概要|
|:--|:--|
|[WIFI Connection API](#Connection_wifi_get)|スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。|
|[WIFI Connection API](#Connection_wifi_put)|スマートデバイスのWIFI機能有効状態を有効に設定する。|
|[WIFI Connection API](#Connection_wifi_delete)|スマートデバイスのWIFI機能有効状態を無効に設定する。|
|[WIFI Connection Status Change Event API](#Connection_wifi_event)|スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Connection API](#Connection_bluetooth_get)|スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。|
|[Bluetooth Connection API](#Connection_bluetooth_put)|スマートデバイスのBluetooth機能有効状態を有効に設定する。|
|[Bluetooth Connection API](#Connection_bluetooth_delete)|スマートデバイスのBluetooth機能有効状態を無効に設定する。|
|[Bluetooth Connection Status Change Event API](#Connection_bluetooth_event)|スマートデバイスのBluetooth機能有効状態(ON/OFF)の変化通知を受領する。Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_put)|スマートデバイスのBluetooth検索可能状態を有効に設定する。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_delete)|スマートデバイスのBluetooth検索可能状態を無効に設定する。|
|[NFC Connection API](#Connection_nfc_get)|スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。|
|[NFC Connection API](#Connection_nfc_put)|スマートデバイスのNFC機能有効状態を有効に設定する。|
|[NFC Connection API](#Connection_nfc_delete)|スマートデバイスのNFC機能有効状態を無効に設定する。|
|[NFC Connection Status Change Event API](#Connection_nfc_event)|スマートデバイスのNFC機能有効状態(ON/OFF)の変化通知を受領する。NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[BLE Connection API](#Connection_ble_get)|スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。|
|[BLE Connection API](#Connection_ble_put)|スマートデバイスのBLE機能有効状態を有効に設定する。|
|[BLE Connection API](#Connection_ble_delete)|スマートデバイスのBLE機能有効状態を無効に設定する。|
|[BLE Connection Status Change Event API](#Connection_ble_event)|スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|

## 機能概要
スマートデバイスとのネットワーク接続情報を提供するAPI

## 参考API
無し

## <a name="Connection_wifi_get">WIFI Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|WIFI機能有効状態。<BR>ON : true<BR>OFF : false|

## <a name="Connection_wifi_put">WIFI Connection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_wifi_delete">WIFI Connection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|wifi|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_wifi_event">WIFI Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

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
    <td>Connection</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>DConnectionMessage*</td>
    <td>-</td>
    <td>接続状態データ(DConnectionMessage*)</td>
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

## <a name="Connection_bluetooth_get">BluetoothConnection API GET

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|Bluetooth機能有効状態<br>ON: true<br>OFF: false|


## <a name="Connection_bluetooth_put">BluetoothConnection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_bluetooth_delete">BluetoothConnection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|bluetooth|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_bluetooth_event">Bluetooth Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)	|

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
    <td>Connection</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>DConnectionMessage*</td>
    <td>-</td>
    <td>Bluetooth機能有効状態データ(DConnectionMessage*)</td>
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

## <a name="Connection_bluetooth_discoverable_put">Bluetooth Discoverable API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|インターフェース名|interface|NSString*|-|bluetooth|
|取得対象属性|attribute|NSString*|-|discoverable|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="Connection_bluetooth_discoverable_delete">Bluetooth Discoverable API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|インターフェース名|interface|NSString*|-|bluetooth|
|取得対象属性|attribute|NSString*|-|discoverable|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="Connection_nfc_get">NFC Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|NFC機能有効状態。<br>ON : true<br>OFF : false|


## <a name="Connection_nfc_put">NFC Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="Connection_nfc_delete">NFC Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|nfc|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_nfc_event">NFC Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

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
    <td>Connection</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>DConnectionMessage*</td>
    <td>-</td>
    <td>NFC機能有効状態データ(DConnectionMessage*)</td>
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


## <a name="Connection_ble_get">BLE Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|enable|BOOL|-|BLE機能有効状態。<br>ON : true<br>OFF : false|

## <a name="Connection_ble_put">BLE Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_ble_delete">BLE Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectionMessageAction|-|DConnectionMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|connection|
|取得対象属性|attribute|NSString*|-|ble|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_ble_event">BLE Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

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
    <td>Connection</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>DConnectionMessage*</td>
    <td>-</td>
    <td>BLE機能有効状態データ(DConnectionMessage*)</td>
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
