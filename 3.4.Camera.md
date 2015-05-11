
## 目次
|API|機能概要|
|:--|:--|
|[Camera Get Zoom API](#camera_get_zoom)|Cameraデバイスの現在の倍率を取得する。|
|[Camera Action Zoom API](#camera_action_zoom)|Cameraデバイスに対してレンズのズームイン・アウト依頼を送る。|

## 機能概要
スマートデバイス(Cameraデバイスなど）のズーム操作機能を提供するAPI。

## 参考API
なし


## <a name="camera_get_zoom">Camera Get Zoom API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Camera Get Zoom API|2.0.0|同期I/F|

### 概要
Cameraデバイスの現在の倍率を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|String|-|取得対象デバイス|
|API名|api|String|-|gotapi|
|プロファイル名|profile|String|-|camera|
|アトリビュート|attribute|String|-|zoom|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|カメラの倍率|zoomPosition|int|カメラの倍率(%)<br>例)<br>QX-10の場合<br>0(%):拡大なし<br>50(%):倍率5倍での 拡大|


## <a name="camera_action_zoom">Camera Action Zoom API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Camera Action Zoom API|2.0.0|同期I/F|

### 概要
Cameraデバイスに対してレンズのズームイン・アウト依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|String|-|取得対象デバイス|
|API名|api|String|-|gotapi|
|プロファイル名|profile|String|-|camera|
|アトリビュート|attribute|String|-|zoom|
|方向|direction|String|-|ズームの方向<br>"in"<br>"out"|
|動作|movement|String|-|ズームの動作<br>in-startで開始して in-stopで終了<br>1shotは開始してから所定位置まで動作する<br>maxはin-startと同じ動作を行う|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
