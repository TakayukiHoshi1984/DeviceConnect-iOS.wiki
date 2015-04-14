
## 目次
|API|機能概要|
|:--|:--|
|[Vibration Start API](#vibration_start)|スマートデバイスに対してバイブ鳴動依頼を送る (どのスマートデバイスを振動させるか、振動パターンの選択)。|
|[Vibration Stop API](#vibration_stop)|スマートデバイスに対してバイブ鳴動停止依頼を送る。|

## 機能概要
スマートデバイスのバイブレーション操作機能を提供するAPI。

## 参考API
http://www.w3.org/TR/2013/CR-vibration-20130723/

## <a name="vibration_start">Vibration Start API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Vibration Start API|2.0.0|同期I/F|

### 概要
スマートデバイスに対してバイブ鳴動依頼を送る (どのスマートデバイスを振動させるか、振動パターンの選択)。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|vibration|
|取得対象属性|attribute|NSString*|-|vibrate|
|属性値|pattern|NSString*|○|カンマ区切りで、震える、止まるを繰り返しバイブレーションする。カンマ区切りされていない場合は、そのms分バイブレーションする。省略された場合は、デバイス毎のMax値分バイブレーションする。デバイス毎にMax値が設定されていない場合は、500ms分バイブレーションする。例)100, 100, 100, 100|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|0:正常応答<br>0以外:異常応答|


## <a name="vibration_stop">Vibration Stop API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Vibration Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに対してバイブ鳴動停止依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|vibration|
|取得対象属性|attribute|NSString*|-|vibrate|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


