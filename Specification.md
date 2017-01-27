# はじめに
　Device ConnectAPIはスマートフォン上で仮想サーバとして動作するWebAPIで、様々なウェアラブルデバイスやIoTデバイスをWebブラウザやアプリから統一的な記述で簡単に利用することができる。<br>
 本ページで定義されているAPIをDevice Connect iOS Message APIといい、Device Connect RESTful APIで定義されたAPIを、iOS Messageで読み替えたAPIとする。<br>
 Device Connect iOSはiOS版のDeviceConnectのプラットフォームである。

この文書のキーワード

* 「しなければならない（ MUST ）」
* 「してはならない（ MUST NOT ）」
* 「要求されている（ REQUIRED ）」
* 「することになる（ SHALL ）」
* 「することはない（ SHALL NOT ）」
* 「する必要がある（ SHOULD ）」
* 「しないほうがよい（ SHOULD NOT ）」
* 「推奨される（ RECOMMENDED ）」
* 「してもよい（ MAY ）」
* 「選択できる（ OPTIONAL ）」

は、[RFC 2119](https://www.ipa.go.jp/security/rfc/RFC2119JA.html)に記述されているように解釈される。


## API仕様
## Messageリクエスト例
### 概要
ProfileのAPI仕様書において、リクエストMessageは、RESTfulで定義されたデータをDevice Connectシステム試作開発_抽象IFに基づきDConnectMessageのフォーマットに変換する。

### 共通パラメータ
アプリケーションはリクエストを送信する際、下記のパラメータを含めること。

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|アクセストークン|accessToken|NSString*|右記参照|Authorization Create Access Token APIで取得したアクセストークン。Availability APIのみ省略可。それ以外のAPIでは必須。|

### アクション一覧
|Method|Action|
|:--|:--|
|GET|DConnectMessageActionGet|
|PUT|DConnectMessageActionPut|
|POST|DConnectMessageActionPost|
|DELETE|DConnectMessageActionDelete|


## Messageレスポンス例
### 概要
ProfileのAPI仕様書において、レスポンス、メッセージはメソッド呼び出しとして返される。

### 共通パラメータ
Device Connect Managerはレスポンスを返却する際に下記のパラメータを含める。デバイスプラグイン側で含める必要はない。

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|マネージャ名|product|NSString*|-|Device Connect ManagerのiOSアプリとしての名前。|
|バージョン|version|NSString*|-|Device Connect Managerのバージョン名。|
|HMAC|hmac|NSString*|右記参照|Device Connect Managerの正当性を示すための署名。アプリケーションが事前にHMAC生成鍵を送信していなかった場合は省略される。|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

### メッセージ例

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>イベントオブジェクト</td>
    <td colspan="2" text-align="left">playStatus</td>
    <td>object</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>
    <td>メディアID</td>
    <td rowspan="5"></td>
    <td text-align="right">mediaId</td>
    <td>NSString*</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>マイムタイプ</td>
    <td text-align="right">mimeType</td>
    <td>NSString*</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>再生状態</td>
    <td text-align="right">status</td>
    <td>NSString*</td>
    <td>・"play" 再生<br>・"mute" ミュート<br>・"unmute" ミュート解除<br>・"pause" 一時停止<br>・"resume" 一時停止解除</td>
  </tr>
  <tr>
    <td>トラック番号</td>
    <td text-align="right">trackNo</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>トラック内の再生位置</td>
    <td text-align="right">pos</td>
    <td>int</td>
    <td>トラックの再生位置を秒単位で返す。</td>
  </tr>
</table>

## エラーレスポンス
### 概要
ProfileのAPI仕様書において、リクエストに対するレスポンスは result が 0以外 のとき、以下の項目を含む。

### レスポンスの共通パラメータ
|論理名|物理名|データ型|説明|
|:--|:--|:--|:--|
|エラーコード|errorCode|int|エラー番号|
|エラーメッセージ|errorMessage|NSString*|エラー内容|

### エラー一覧
|エラーコード|エラー内容|
|:--|:--|
|1|原因不明のエラー|
|2|未サポートプロファイルエラー|
|3|未サポートアクション(HTTPメソッド)エラー|
|4|未サポートアトリビュートエラー|
|5|デバイスID未設定エラー|
|6|デバイス発見失敗エラー|
|7|タイムアウトエラー|
|8|未知のインターフェースへのアクセスエラー|
|9|バッテリー低下による操作不能エラー|
|10|不正なリクエストパラメータエラー|
|11|認証エラー|
|12|アクセストークン有効期限切れエラー|
|13|アクセストークン未設定エラー|
|14|スコープ外へのアクセスエラー|
|15|認証時にクライアントIDを発見できなかったエラー|
|16|デバイス状態異常エラー|
|17|サーバー状態異常エラー|
|18|リクエストの発行元が不正|
|19|リクエストURLが不正|
|20|Profile名が不正|

# リソースへのアクセス方法
 DeviceConnectでは、リソースへのアクセス方法として、Webサーバを利用する場合とfilesプロファイルを利用する場合の二つの場合がある。ここでは、それぞれの場合のリソースへのアクセス方法について説明する。
## Webサーバで起動する
### リソースの受信
　Device Connect APIでは、レスポンスにURIを返却して、アプリから直接デバイスプラグインが立ち上げたサーバにアクセスして、リソースを提供することができる。<br>
　以下にWebサーバを利用したリソースの受信についての流れを記す。
#### 受信の流れ
1. デバイスプラグインは、デバイスから取得したデータをWebサーバのドキュメントルートとして用意されている、端末内のフォルダにファイルとして保存し、そのURIを返却する。
2. UIアプリは、返却されたURIに対してデータを取得することで、ファイルのデータを取得することができる。

<a href="img_Specification/android_ios_js_receive_webserver_sequence.png" target="_blank">
<img src="img_Specification/android_ios_js_receive_webserver_sequence.png" border="0"
 width="574" height="405" alt="" /></a><br>


### リソースの送信
　DeviceConnectAPIでは、クライアント側にサーバを用意する機能を持たないため、Webサーバによるリソースの送信は非推奨としている。

## Filesプロファイルを使用する
 デDeviceConnectManagerとデバイスプラグイン間のやりとりは、DConnectMessageで行なっているが、ファイルなどのバイナリのやりとりはAssets-Libraryあるいはファイルを用いて処理を行う。<br>
<br>
iOS側ではこの問題はないが、仕様を合わせるためにAssets-Libraryあるいはファイルを使用してリソースのやりとりを行う。<br>
<br>
また、一度のやりとりで送信・受信できるバイナリの個数は1個とする。<br>
　ここでは、FilesプロファイルをNSFileHandle or AssetsLibraryという形で表現している。NSFileHandle or AssetsLibraryは、iOS側のFilesProfileを実現しているクラスで、デバイスプラグインで一時的にファイルを保持する機能を持つ。NSFileHandleあるいは、AssetsLibraryを使用してファイルの送受信を行なっている。<br>
　
### リソースの受信
デバイスにあるリソースをUIアプリから取得する場合の処理の流れを説明する。<br>
ここでのリソースは、デバイスが持っているデータであり、カメラであれば写真データあるいは動画データである。ここでは、配信中のストリーミングデータなどは扱わない。<br>
<br>
ファイルのリストは、File List APIで取得することができる。<br>
詳しくは、[FileProfile](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/File-Profile)のWikiを参照すること。<br>

#### 受信の流れ
1. デバイスプラグインは、デバイスから取得したデータを端末内のフォルダにファイルとして保存し、そのURIを返却する。
2. DeviceConnectManagerでは、返却されたURIをFilesプロファイルで取得できるURIに変換しUIアプリに返却する。
3. UIアプリは、返却されたURIに対してデータを取得することで、ファイルのデータを取得することができる。

<a href="img_Specification/ios_files_receive_sequence.png" target="_blank">
<img src="img_Specification/ios_files_receive_sequence.png" border="0"
 width="574" height="405" alt="" /></a><br>

### リソースの送信
UIアプリからデバイスへバイナリデータを送信する場合の処理の流れを説明する。

#### 送信の流れ
1. UIアプリからDeviceConnectManagerへはマルチパートを使いデータを送信する(すでにアップロードしたデータのURIを渡すことでもデータの送信が可能)。
2. DeviceConnectManagerは、送られてきたマルチパートのデータを解析し、バイナリデータ部分をFileProviderに保存してURIを作成する。
3. 作成したURIをDeviceConnectメッセージに格納し、デバイスプラグインへ通知する。
4. デバイスプラグインでは、FileProviderを経由してバイナリデータを取得し、デバイスに送信する。

|マルチパートサンプル|
|:--|
|Content-Type: multipart/form-data;<br>boundary=----WebKitFormBoundaryp7MA4YWxkTrZu0gW<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="accessToken"<br><br>xxxxx<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="serviceId"<br><br>localhost.deviceconnect.org<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="path"<br><br>/test/test.png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="mimeType"<br>image/png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="data"; filename="ic_launcher.png"<br>Content-Type: image/png<br>＜binary省略＞<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C|

以下に大まかなシーケンス図を示す。<br>
<a href="img_Specification/ios_files_send_sequence.png" target="_blank">
<img src="img_Specification/ios_files_send_sequence.png" border="0"
  width="574" height="405" alt="" /></a><br>
 
# イベント
　デバイスの情報を、デバイスプラグインを通じて、非同期でHTMLアプリへ配信する機能である。<br>
例えば、ネットワーク検知情報、センサーイベント情報、楽曲再生状態変更(再生/一時停止/再開/停止)情報などの配信情報を指す。イベントの受信を開始するためには、それぞれのプロファイルで定義されているEvent APIをHTMLアプリ側で実行する。<br>
　イベントは、WebSocketを通して配信される。WebSocketを開く時に、識別子としてアクセストークンの指定が必要になる。アクセストークンの値は、基本的に[Authorization](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/Authorization-Profile)で取得した値を指定することが推奨される。ただし、Authorizationを使用していない場合のアクセストークンの値は、可能なかぎり長くランダムな文字列とすることが推奨される。<br>
　WebSocketを開く時に指定したアクセストークンは、イベントの配信先の識別子とするために、イベントを登録・解除するときにも指定が必要となる。ただし、WebSocketを閉じる時には必要ない。<br>
　アクセストークンを取り直した場合には、WebSocketも作り直す必要があるため、注意すること。<br>
　
#### イベント配信の流れ
1. UIアプリ側でイベントを受け取るためのWebSocketを開く。
2. DeviceConnectManagerにイベントの配信登録をする。
3. イベントの配信登録を受け取ったデバイスプラグインはデバイスに対してイベント配信要求をする。
4. WebSocketを通じて、デバイスからデータを受け取ったデバイスプラグインが配信しているデータを受け取る。
5. イベントを停止する場合は、DeviceConnectManagerにイベントの配信解除をする。
6. イベントの配信解除を受け取ったデバイスプラグインは、デバイスに対してイベント配信停止要求をする。
7. イベントの配信を完全に終了する場合は、WebSocketを閉じる。
<a href="img_Specification/event_sequence.png" target="_blank">
<img src="img_Specification/event_sequence.png" border="0"
 width="574" height="405" alt="" /></a><br>
 イベントのフォーマットについては、[こちら](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/Event-Profile)を参照。



# ストリーミング
Device Connect APIでは、レスポンスにURIを返却して、アプリから直接デバイスプラグインが立ち上げたサーバにアクセスして、自由なデータのやり取りを提供する。<br>
例えば、カメラのプレビュー画像を取得し続け、Webサーバを通して配信することができる。<br>
[PUT /mediaStreamRecording/preview](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/MediaStreamRecording-Profile#mediastream_preview_put)により、Previewの開始を行う。<br>
[DELETE /mediaStreamRecording/preview](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/MediaStreamRecording-Profile#mediastream_preview_delete)により、Previewの停止を行う。<br>

#### ストリーミングの流れ
1. UIアプリ側でDeviceConnectManagerにストリーミング開始要求をする。
3. ストリーミング開始要求を受け取ったデバイスプラグインはデバイスに対してストリーミングの開始を要求をする。
4. Webサーバを通じてストリーミングデータの配信を行う。
5. デバイスプラグインは、DeviceConnectManagerを経由してUIアプリにストリーミング先のURIを返す。
6. UIアプリは、受け取ったURIにアクセスし、ストリーミングデータを取得する。
7. ストリーミングを停止する場合は、UIアプリ側でDeviceConnectManagerにストリーミング終了要求をする。
8. 終了要求を受け取ったデバイスプラグインは、ストリーミングを停止する。
以下にPreviewの流れを記す。
<a href="img_Specification/streaming_sequence.png" target="_blank">
<img src="img_Specification/streaming_sequence.png" border="0"
 width="574" height="405" alt="" /></a><br>

