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
Device Connect iOS Message APIはDevice Connect RESTful APIで定義されたAPIを、iOS Messageで読み替えたAPIとする。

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

## リソースへのアクセス方法
DeviceConnectManagerとデバイスプラグイン間のやりとりは、DConnectMessageで行なっているが、ファイルなどのバイナリのやりとりはAssets-Libraryあるいはファイルを用いて処理を行う。<br>
<br>
iOS側ではこの問題はないが、仕様を合わせるためにAssets-Libraryあるいはファイルを使用してリソースのやりとりを行う。<br>
<br>
また、一度のやりとりで送信・受信できるバイナリの個数は1個とする。

### リソースの受信
デバイスにあるリソースをUIアプリから取得する場合の処理の流れを説明する。<br>
ここでのリソースは、デバイスが持っているデータであり、カメラであれば写真データあるいは動画データである。ここでは、配信中のストリーミングデータなどは扱わない。<br>
<br>
ファイルのリストは、File List APIで取得することができる。<br>
詳しくは、FileProfileのWikiを参照すること。<br>

#### 受信の流れ
1. デバイスプラグインは、デバイスから取得したデータを端末内のフォルダにファイルとして保存し、そのURIを返却する。
2. DeviceConnectManagerでは、返却されたURIをFilesプロファイルで取得できるURIに変換しUIアプリに返却する。<br>
**※Filesプロファイルについては、[こちら](https://github.com/TakayukiHoshi1984/DeviceConnect-JS/wiki/Specification#%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E6%96%B9%E6%B3%95)を参照。**

3. UIアプリは、返却されたURIに対してデータを取得することで、ファイルのデータを取得することができる。

以下に大まかなシーケンス図を示す。<br>
<a href="img_Specification/resource_receive.png" target="_blank">
<img src="img_Specification/resource_receive.png" border="0"
 width="862" height="508" alt="" /></a><br>

### リソースの送信
UIアプリからデバイスへバイナリデータを送信する場合の処理の流れを説明する。

#### 送信の流れ
1. UIアプリからDeviceConnectManagerへはマルチパートを使いデータを送信する(すでにアップロードしたデータのURIを渡すことでもデータの送信が可能)。
2. DeviceConnectManagerは、送られてきたマルチパートのデータを解析し、バイナリデータ部分をAssets-Libraryあるいはファイルに保存してURIを作成する。
3. 作成したURIをDeviceConnectメッセージに格納し、デバイスプラグインへ通知する。
4. デバイスプラグインでは、Assets-Libraryあるいはファイルを経由してバイナリデータを取得し、デバイスに送信する。

|マルチパートサンプル|
|:--|
|Content-Type: multipart/form-data;<br>boundary=----WebKitFormBoundaryp7MA4YWxkTrZu0gW<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="accessToken"<br><br>xxxxx<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="serviceId"<br><br>localhost.deviceconnect.org<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="path"<br><br>/test/test.png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="mimeType"<br>image/png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="data"; filename="ic_launcher.png"<br>Content-Type: image/png<br>＜binary省略＞<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C|

以下に大まかなシーケンス図を示す。<br>
<a href="img_Specification/resource_send.png" target="_blank">
<img src="img_Specification/resource_send.png" border="0"
 width="862" height="508" alt="" /></a><br>
