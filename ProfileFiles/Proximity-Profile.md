
## 目次
|API|機能概要|
|:--|:--|
|[Proximity Device Event API](#proximity_device)|スマートデバイスの近接センサーの物の検知を通知する。スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。|
|[Proximity User Event API](#proximity_user)|スマートデバイスの近接センサーのユーザ検知を通知する。ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。|

## 機能概要
スマートデバイスの近接センサーの物/人の検知を通知するAPI。

## 参考API
http://www.w3.org/TR/2013/CR-proximity-20131001/

## <a name="proximity_device">Proximity Device Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Proximity Device Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの近接センサーの物の検知を通知する。
スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。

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
    <td>proximity</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ondeviceproximity</td>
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
    <td colspan="2" text-align="center">proximity</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>近接センサーデータ</td>
  </tr>
  <tr>
    <td>近接距離</td>
    <td rowspan=5></td>
    <td>value</td>
    <td>double</td>
    <td>○</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>近接距離最小値</td>
    <td>min</td>
    <td>double</td>
    <td>○</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>近接距離最大値</td>
    <td>max</td>
    <td>double</td>
    <td>○</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>閾値</td>
    <td>threshold</td>
    <td>double</td>
    <td>○</td>
    <td>cm単位の距離の閾値。</td>
  </tr>
  <tr>
    <td>距離識別子</td>
    <td>range</td>
    <td>NSString</td>
    <td>○</td>
    <td>距離に応じた文字列。IMMEDIATE,NEAR,FAR,UNKNOWN</td>
  </tr>
</table>

## <a name="proximity_user">Proximity User Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Proximity User Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの近接センサーのユーザ検知を通知する。
ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。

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
    <td>proximity</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onuserproximity</td>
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
    <td colspan="2" text-align="center">proximity</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>近接センサーデータ</td>
  </tr>
  <tr>
    <td>近接の有無</td>
    <td></td>
    <td>near</td>
    <td>BOOL</td>
    <td>-</td>
    <td>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td>
  </tr>

</table>
