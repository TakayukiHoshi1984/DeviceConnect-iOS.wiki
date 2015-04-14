
## 目次
|API|機能概要|
|:--|:--|
|[MediaStream Recording MediaRecorder API](#mediastream_mediarecorder)|スマートデバイスから使用可能なカメラの一覧を取得する。|
|[MediaStream Recording Take Photo API](#mediastream_takephoto)|スマートデバイスに対して写真撮影依頼を送る。|
|[MediaStream Recording Record API](#mediastream_record)|スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。|
|[MediaStream Recording Pause API](#mediastream_pause)|スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。|
|[MediaStream Recording Resume API](#mediastream_resume)|スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。|
|[MediaStream Recording Stop API](#mediastream_stop)|スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。|
|[MediaStream Recording MuteTrack API](#mediastream_mutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。|
|[MediaStream Recording UnmuteTrack API](#mediastream_unmutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。|
|[MediaStream Recording Options API GET](#mediastream_options_get)|スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。|
|[MediaStream Recording Options API PUT](#mediastream_options_put)|スマートデバイスに対して、オプション(マイムタイプ、画像の横幅、画像の縦幅)を設定する。サポートされていないオプションが指定された場合には、エラーのレスポンスを返し、元々設定されていたオプションを維持する。|
|[MediaStream Recording Take a Picture Event API](#mediastream_onphoto_event)|スマートデバイスの写真撮影通知を受信する。|
|[MediaStream Recording Data Available Event API](#mediastream_preview)|スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。|
|[MediaStream Recording Status Change Event API](#mediastream_change_event)|スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知を受信する。|

## 機能概要
スマートデバイスによる写真撮影、動画録画または音声録音などの操作を行う。

## 参考API
http://www.w3.org/TR/2013/WD-mediastream-recording-20130205/

## 備考
W3Cではスマートデバイスの動画撮影または音声録音の開始、終了、一時停止、再開、ミュート、ミュート解除、エラー発生、警告発生の通知毎にイベント関数(onrecording、onstop、onpause、onresume、onmutetrack、onunmutetrack、onerror、onwarning)を用意しているが、これらの情報は動画撮影または音声録音の状態変化という一つのイベントにまとめる方が汎用的と考え、"MediaStream Recording Status Change Event API"を定義する。

## <a name="mediastream_mediarecorder">MediaStream Recording MediaRecorder API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MediaRecorder API|2.0.0|同期I/F|

### 概要
スマートデバイスから使用可能なカメラの一覧を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|mediarecorder|

### レスポンス
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">recorder</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>カメラデータ(DConnectMessage*)の配列</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="7"></td>
    <td >id</td>
    <td>NSString*</td>
    <td>-</td>
    <td>カメラを識別するID。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >name</td>
    <td>NSString*</td>
    <td>-</td>
    <td>カメラの名前。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >state</td>
    <td>NSString*</td>
    <td>-</td>
    <td>"inactive": 停止中<br>"recording": レコーディング中<br>"paused": 一時停止中</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >imageWidth</td>
    <td>int</td>
    <td>-</td>
    <td>レコーダーの横幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >imageHeight</td>
    <td>int</td>
    <td>-</td>
    <td>レコーダーの縦幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >mimeType</td>
    <td>NSString*</td>
    <td>-</td>
    <td>レコーダーのエンコードするタイプ。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >config</td>
    <td>NSString*</td>
    <td>-</td>
    <td>カメラに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

## <a name="mediastream_takephoto">MediaStream Recording Take Photo API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take Photo API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して写真撮影依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|takephoto|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|URI|uri|NSString*|-|撮影を行った写真のContentProviderのURI|
|ファイルパス|path|NSString*|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|	

## <a name="mediastream_record">MediaStream Recording Record API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Record API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。
MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|record|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|
|タイムスライス|timeslice|long|○|動画・音声入力などから得られた1フレームを新たに出力先メディアに書き出すまでの待ち時間。単位はミリ秒。1000/timesliceが出力メディアの固定フレームレート（フレーム/秒）に相当する。省略された場合には、デバイス毎の挙動でフレーム書き出しを行う。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|URI|uri|NSString*|-|撮影、録音を行ったファイルのContentProviderのURI|
|ファイルパス|path|NSString*|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|

## <a name="mediastream_pause">MediaStream Recording Pause API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Pause API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|pause|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|

|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_resume">MediaStream Recording Resume API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Resume API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|resume|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_stop">MediaStream Recording Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|stop|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_mutetrack">MediaStream Recording MuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|mutetrack|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_unmutetrack">MediaStream Recording UnmuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording UnmuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|unmutetrack|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_options_get">MediaStream Recording Options API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|options|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>画像の横幅</td>
    <td colspan="2" text-align="center">imageWidth</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>サポートしているカメラの横幅の範囲。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >min</td>
    <td>int</td>
    <td>-</td>
    <td>サポートしているカメラの横幅の最小値単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >max</td>
    <td>int</td>
    <td>-</td>
    <td>サポートしているカメラの横幅の最大値単位はピクセル。</td>
  </tr>
  <tr>
    <td>画像の縦幅</td>
    <td colspan="2" text-align="center">imageHeight</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>サポートしているカメラの縦幅の範囲。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >min</td>
    <td>int</td>
    <td>-</td>
    <td>サポートしているカメラの縦幅の最小値単位はピクセル。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >max</td>
    <td>int</td>
    <td>-</td>
    <td>サポートしているカメラの縦幅の最大値単位はピクセル。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td colspan="2" text-align="center">mimeType</td>
    <td>NSArray*</td>
    <td>-</td>
    <td>動画録画・音声録音するときのエンコードするタイプの一覧</td>
  </tr>

</table>

## <a name="mediastream_options_put">MediaStream Recroding Options API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|mediastream_recording|
|取得対象属性|attribute|NSString*|-|options|
|ターゲット|target|NSString*|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|
|動画録画するときの横幅|imageWidth|int|-|単位はピクセル。|
|動画録画するときの縦幅|imageHeight|int|-|単位はピクセル。|
|MIMEタイプ|mimeType|NSString*|-|動画録画・音声録音するときのエンコードするタイプ。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_onphoto_event">MediaStream Recording Take a Picture Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take a Picture Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの写真撮影通知を受信する。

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
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onphoto</td>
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
    <td colspan="2" text-align="center">photo</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>写真データ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td rowspan=2></td>
    <td >path</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>NSString*</td>
    <td>-</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
</table>

## <a name="mediastream_preview">MediaStream Recording Data Available Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Data Available Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスで動画撮影中、イベントプラグインまたは周辺機器にプレビュー画像を通知するためのイベントです。
このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装に任せられています。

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
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ondataavailable</td>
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
    <td colspan="2" text-align="center">media</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>メディアデータ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td rowspan=2></td>
    <td >uri</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイルのContentProviderのURI。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>NSString*</td>
    <td>-</td>
    <td>録画・録音が開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
</table>


## <a name="mediastream_change_event">MediaStream Recording Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスでの写真撮影、動画撮影または音声録音の状態変化通知を受信する。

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
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onrecordingchange</td>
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
    <td colspan="2" text-align="center">media</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>メディアデータ(DConnectMessage*)</td>
  </tr>
  <tr>
    <td>状態</td>
    <td rowspan=4></td>
    <td >status</td>
    <td>NSString*</td>
    <td>-</td>
    <td>状態を識別する文字列。動画撮影、音声録音の状態を表す。<br>"recording" : 開始<br>"stop" : 終了<br>"pause" : 一時停止<br>"resume" : 再開<br>"mutetrack" : ミュート<br>"unmutetrack" : ミュート解除<br>"error" : エラー発生<br>"warning" : 警告発生</td>
  </tr>
  <tr>
    <td>ファイルパス</td>
    <td >path</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>NSString*</td>
    <td>-</td>
    <td>録画・録音が開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>エラーメッセージ</td>
    <td >errorMessage</td>
    <td>NSString*</td>
    <td>-</td>
    <td>エラー、警告内容を伝える文字列。状態が error、warning の時のみ付加される。省略可能。</td>
  </tr>
</table>