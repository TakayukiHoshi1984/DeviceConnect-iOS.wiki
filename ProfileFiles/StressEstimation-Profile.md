## 目次
|API|機能概要|
|:--|:--|
|[Stress Estimation API](#stressEstimation)|デバイスのストレス推定計測イベントを通知する。|


## 機能概要
デバイスのストレス推定のイベントを通知するための機能。

## 参考API
### HitoeSDK
https://dev.smt.docomo.ne.jp/?p=docs.api.page&api_name=iot_control&p_name=sdk#tag01

## <a name="stressEstimation">Stress Estimation API</a>
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Stress Estimation API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのストレス推定計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/stressEstimation/onStressEstimation|application/json|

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
    <td>stressEstimation</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onStressEstimation</td>
  </tr>
  <tr>

    <td>セッションID</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>

    <td>StressEstimationオブジェクト</td>
    <td colspan="2" text-align="center">stress</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>検出値、検出したデバイスの情報を取得する。</td>
  </tr>
  <tr>

    <td>LFHF値</td>
    <td rowspan="50"></td>
    <td >lfhf</td>
    <td>double</td>
    <td>-</td>
    <td>ターゲットデバイスによって測定されたLFHF値</td>
  </tr>
    <tr>

    <td>ストレス推定のタイムスタンプ</td>
    <td >timeStamp</td>
    <td>long</td>
    <td>-</td>
    <td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td>
  </tr>
  <tr>

    <td>ストレス推定のタイムスタンプ文字列</td>
    <td >timeStampNSString*</td>
    <td>NSString*</td>
    <td>-</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>

</table>

