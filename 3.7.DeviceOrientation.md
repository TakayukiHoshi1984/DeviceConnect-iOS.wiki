

## 目次
|API|機能概要|
|:--|:--|
|[DeviceOrientation Event API](#device_orientation)|スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）をイベントプラグインまたは周辺機器に通知するためのイベントです。スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。|

## 機能概要
スマートデバイスからのセンサー操作機能を提供するAPI。

## 参考API
http://dev.w3.org/geo/api/spec-source-orientation.html

## <a name="device_orientation">DeviceOrientation Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|DeviceOrientation Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）をイベントプラグインまたは周辺機器に通知するためのイベントです。
スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。


### メッセージ
<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>

    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>deviceorientation</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ondeviceorientation</td>
  </tr>
  <tr>

    <td>セッションID</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>

    <td>オブジェクト</td>
    <td colspan="3" text-align="center">orientation</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(DConnectMessage*)</td>
  </tr>
  <tr>

    <td >オブジェクト</td>
    <td rowspan="13"></td>
    <td colspan="2">acceleration</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>加速度のオブジェクト</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>x軸方向への加速度（m/s2）</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>y軸方向への加速度（m/s2）</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >z</td>
    <td>double</td>
    <td>○</td>
    <td>z軸方向への加速度（m/s2）</td>
  </tr>

  <tr>

    <td >オブジェクト</td>
    <td colspan="2">accelerationIncludingGravity</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>重力込みの加速度のオブジェクト</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>x軸方向への重力込みの加速度（m/s2）</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>y軸方向への重力込みの加速度（m/s2）</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >z</td>
    <td>double</td>
    <td>○</td>
    <td>z軸方向への重力込みの加速度（m/s2）</td>
  </tr>

  <tr>

    <td >オブジェクト</td>
    <td colspan="2">rotationRate</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>角速度のオブジェクト</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td rowspan="3"></td>
    <td >alpha</td>
    <td>double</td>
    <td>○</td>
    <td>z軸回りの角速度(degree/s)</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >beta</td>
    <td>double</td>
    <td>○</td>
    <td>x軸回りの角速度(degree/s)</td>
  </tr>
  <tr>

    <td>属性値</td>
    <td >gamma</td>
    <td>double</td>
    <td>○</td>
    <td>y軸回りの角速度(degree/s)</td>
  </tr>

  <tr>

    <td>属性値</td>
    <td colspan="2" text-align="center">interval</td>
    <td>long</td>
    <td>-</td>
    <td>インターバル(単位: ミリ秒)</td>
  </tr>
</table>
