## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Canvas Draw Image API](#canvas_draw_image)      |デバイスに画像を描画する。|
|[Canvas Delete Image API](#canvas_delete_image)      |デバイスに描画した画像を削除する。|

## 機能概要
デバイスに画像を描画・削除する機能を提供するAPI。

## 参考API
W3C HTML Canvas 2D Context (11 Drawing images to the canvas)<br>
http://www.w3.org/TR/2dcontext/#drawing-images-to-the-canvas

##  <a name="canvas_draw_image">Canvas Draw Image API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Canvas Draw Image API|2.0.0|同期I/F|

### 概要
デバイスに画像を描画する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|canvas|
|アトリビュート|attribute|NSString*|-|drawimage|
|MIMEタイプ|mimeType|NSString*|○|表示する画像のMimeType。|
|ファイルのbinary|data|byte[]|○|表示する画像ファイルのbinary。uriと同時に省略することはできない。両方指定した場合の挙動は未定。|
|ファイルのURI|uri|NSString*|○|表示する画像ファイルのURI。dataと同時に省略することはできない。両方指定した場合の挙動は未定。|
|デバイスが持つ空間の左上を原点としたx座標|x|int|○|0～デバイスの空間領域。等倍描画モードの場合のみ有効。|
|デバイスが持つ空間の左上を原点としたy座標|y|int|○|0～デバイスの空間領域。等倍描画モードの場合のみ有効。|
|画像描画モード|mode|NSString*|○|(省略時)：等倍描画モード。座標(x, y)に画像の左上隅がくるように描画する。<br>scales：スケールモード。アスペクト比を保持して最大限に拡大して画面中央に描画する。x, y座標は無効。<br>fills：フィルモード。等倍の画像を並べて画面全体に敷き詰めるように描画する。x, y座標は無効。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


##  <a name="canvas_delete_image">Canvas Delete Image API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Canvas Delete Image API|2.0.0|同期I/F|

### 概要
デバイスに描画した画像を削除する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
