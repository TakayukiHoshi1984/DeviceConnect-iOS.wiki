## 目次
|API|機能概要|
|:--|:--|
|[Health HeartRate API](#health_heartrate)|デバイスの心拍数計測イベントを通知する。|


## 機能概要
デバイスのHealth関連のイベントを通知するための機能。

## 参考API
[https://www.bluetooth.org/en-us/specification/assigned-numbers/health-device-profile](https://www.bluetooth.org/en-us/specification/assigned-numbers/health-device-profile)


## <a name="health_heartrate">Health HeartRate API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Health HeartRate API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスの心拍数計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/health/heartrate|application/json|

### メッセージ
<table>
  <tr>
    <td><b>論理名</b></td>
    <td><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>サービスID</td>
    <td ">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>

    <td>プロファイル名</td>
    <td>profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>health</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td>attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>heartrate</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td >sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>

    <td>心拍数</td>
    <td >heartRate</td>
    <td>double</td>
    <td>-</td>
    <td>心拍数</td>
  </tr>
</table>
