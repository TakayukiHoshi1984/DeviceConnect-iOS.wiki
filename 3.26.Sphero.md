
## 目次
|API|機能概要|
|:--|:--|
|[Quaternion Event API](#quaternion)|Spheroの四元数を通知するイベント。|
|[Locator Event API](#locator)|Spheroの位置と速度を通知するイベント。|
|[Collision Event API](#collision)|Spheroの衝突を通知するイベント。|

## 機能概要
 Spheroが搭載しているいくつかのセンサー検知を通知するAPI。

## 参考API
なし

## <a name="quaternion">Quaternion Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Quaternion Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの四元数を通知するイベント。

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
    <td>sphero</td>
  </tr>
  <tr>

    <td>インターフェース名</td>
    <td colspan="3" text-align="center">interface</td>
    <td>NSString*</td>
    <td>-</td>
    <td>quaternion</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onquaternion</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
    <tr>

    <td>オブジェクト</td>
    <td colspan="3" text-align="center">quaternion</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>四元数オブジェクト</td>
  </tr>
  <tr>

    <td >q0</td>
    <td rowspan=5></td>
    <td colspan="2">q0</td>
    <td>double</td>
    <td>-</td>
    <td>i軸</td>
  </tr>
  <tr>

    <td>q1</td>
    <td colspan="2">q1</td>
    <td>double</td>
    <td>-</td>
    <td>j軸</td>
  </tr>
  <tr>

    <td>q2</td>
    <td colspan="2">q2</td>
    <td>double</td>
    <td>-</td>
    <td>k軸</td>
  </tr>
  <tr>

    <td>q3</td>
    <td colspan="2">q3</td>
    <td>double</td>
    <td>-</td>
    <td>s軸</td>
  </tr>
  <tr>

    <td>インターバル</td>
    <td colspan="2">interval</td>
    <td>double</td>
    <td>-</td>
    <td>計測のインターバル<br>(単位: ミリ秒)</td>
  </tr>
</table>



## <a name="locator">Locator Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Locator Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの位置と速度を通知するイベント。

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
    <td>sphero</td>
  </tr>
  <tr>

    <td>インターフェース名</td>
    <td colspan="3" text-align="center">interface</td>
    <td>NSString*</td>
    <td>-</td>
    <td>locator</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onlocator</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>

    <td>オブジェクト</td>
    <td colspan="3" text-align="center">locator</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>Spheroの位置座標オブジェクト</td>
  </tr>
  <tr>

    <td>位置のx座標</td>
    <td rowspan=4></td>
    <td colspan="2">positionX</td>
    <td>double</td>
    <td>-</td>
    <td>位置のx座標<br>(単位: cm)</td>
  </tr>
  <tr>

    <td>位置のy座標</td>
    <td colspan="2">positionY</td>
    <td>double</td>
    <td>-</td>
    <td>位置のy座標<br>(単位:cm)</td>
  </tr>
  <tr>

    <td>速度のx座標</td>
    <td colspan="2">velocityX</td>
    <td>double</td>
    <td>-</td>
    <td>速度のx座標<br>(単位:cm/s)</td>
  </tr>
  <tr>

    <td>速度のy座標</td>
    <td colspan="2">velocityY</td>
    <td>double</td>
    <td>-</td>
    <td>速度のy座標<br>(単位:cm/s)</td>
  </tr>

</table>


## <a name="collision">Collision Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Collision Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Spheroの衝突を通知するイベント。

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
    <td>sphero</td>
  </tr>
  <tr>

    <td>インターフェース名</td>
    <td colspan="3" text-align="center">interface</td>
    <td>NSString*</td>
    <td>-</td>
    <td>collision</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>oncollision</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
    <tr>

    <td>イベントオブジェクト</td>
    <td colspan="3" text-align="center">collision</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>


    <td >衝突加速度</td>
    <td rowspan="12"></td>
    <td colspan="2">impactAcceleration</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>加速度のオブジェクト</td>
  </tr>
  <tr>


    <td>x軸成分</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>x軸方向への加速度(cm/s2)</td>
  </tr>
  <tr>


    <td>y軸成分</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>y軸方向への加速度(cm/s2)</td>
  </tr>
  <tr>


    <td>z軸成分</td>
    <td >z</td>
    <td>double</td>
    <td>○</td>
    <td>￼z軸方向への加速度(cm/s2)</td>
  </tr>

  <tr>


    <td >衝突軸</td>
    <td colspan="2">impactAxis</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>￼衝突軸のオブジェクト</td>
  </tr>
  <tr>


    <td>x軸成分</td>
    <td rowspan="2"></td>
    <td >x</td>
    <td>BOOL</td>
    <td>○</td>
    <td>￼衝突軸を示すために使用されるx座標</td>
  </tr>
  <tr>


    <td>y軸成分</td>
    <td >y</td>
    <td>BOOL</td>
    <td>○</td>
    <td>￼衝突軸を示すために使用されるy座標</td>
  </tr>
  <tr>


    <td >衝突力</td>
    <td colspan="2">impactPower</td>
    <td>DConnectMessage*</td>
    <td>○</td>
    <td>￼衝突力値のオブジェクト</td>
  </tr>
  <tr>


    <td>x軸成分</td>
    <td rowspan="2"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>￼衝突力値を有するx座標</td>
  </tr>
    <tr>


    <td >y軸成分</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>￼衝突力値を有するy座標</td>
  </tr>

  <tr>


    <td>衝突速度</td>
    <td colspan="2">impactSpeed</td>
    <td>double</td>
    <td>○</td>
    <td>￼￼衝突速度(単位: cm/s)</td>
  </tr>
  <tr>


    <td >タイムスタンプ</td>
    <td colspan="2">impactTimestamp</td>
    <td>double</td>
    <td>○</td>
    <td>衝突した時間のタイムスタンプ(単位: ミリ秒)</td>
  </tr>
</table>


