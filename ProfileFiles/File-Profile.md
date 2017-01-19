

## 目次
|API|機能概要|
|:--|:--|
|[File Send API](#file_send)|スマートデバイスに対して、テキストや画像、音声、動画（リソースも含む）を渡す。|
|[File Receive API](#file_receive)|スマートデバイスへの、テキスト（歩数、消費カロリー、睡眠時間などのバイナリーの任意のデータ）や画像、音声、動画（リソースも含む）を受け取る。|
|[File List API](#file_list)|スマートデバイスに保存されているファイルの一覧を取得する。オプション機能として、マイムタイプによるフィルタリングや、並び順の指定が可能。|
|[File Remove API](#file_remove)|スマートデバイスに対して、ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）またはディレクトリを削除する。|
|[Make Directory API](#file_make_directory)|スマートデバイスに対して、ディレクトリの作成要求を渡す。|
|[Remove Directory API](#file_remove_directory)|スマートデバイスに対して、ディレクトリの削除要求を渡す。|

## 機能概要
スマートデバイスに対してのファイル操作機能を提供するAPI。

##ベースAPI
http://dev.w3.org/2009/dap/file-system/file-writer.html
http://dev.w3.org/2009/dap/file-system/file-dir-sys.html

## <a name="file_send">File Send API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|File Send API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、テキストや画像、音声、動画（リソースも含む）を渡す。
ディレクトリの作成も可能。再帰的にディレクトリを作成することも可能。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|	
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|send|
|ファイルパス|path|NSString*|-|ファイルパス|
|ファイルタイプ|mimeType|NSString*|-|送信するファイルのマイムタイプ|
|ファイルのbinary|data|byte[]|○|送信するファイルのbinary。uriと同時に省略することはできない。両方指定した場合はdataが優先され、uriは無視される。|
|URI|uri|NSString*|○|Assets-LibraryあるいはファイルのURI。このURIに送信するデータを格納する。dataと同時に省略することはできない。両方指定した場合はdataが優先され、uriは無視される。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|パス|path|NSString*|-|渡したファイル名が含まれたファイルパスが返される。|

## <a name="file_receive">File Receive API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|File Receive API|2.0.0|同期I/F|

### 概要
スマートデバイスへの、テキスト（歩数、消費カロリー、睡眠時間などのバイナリーの任意のデータ）や画像、音声、動画（リソースも含む）を受け取る。
		
### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|receive|
|パス|path|NSString*|-|ファイルパス。|


### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|マイムタイプ|mimeType|NSString*|-|URIデータのマイムタイプ。|
|URI|uri|NSString*|-|ContentProviderのURIこのURIからデータを読み込む。|


## <a name="file_list">File List API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|File List API|2.0.0|同期I/F|

### 概要
スマートデバイスに保存されているファイルの一覧を取得する。オプション機能として、マイムタイプによるフィルタリングや、並び順の指定が可能。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|list|
|パス|path|NSString*|○|検索対象のディレクトリ。省略されたらそのデバイスプラグインのアプリがもつディレクトリのルートディレクトリを指定する。 例)/files/test/|
|マイムタイプ|mimeType|NSString*|○|情報を取得するファイルの種別ごとに区切りたい場合は、mimeTypeを指定する 例)image/png|
|取得ファイルの並び順|order|NSString*|○|取得する一覧のエントリの並び順。昇順はascで、降順はdescを後ろに指定する。並び順として選択する行をカンマ区切りでレスポンスの物理名を選択する。例)updateDate,asc|
|取得件数の始まり|offset|int|○|取得できるファイル数が多いときに、表示開始位置を指定できる。例)4|
|取得件数の制限|limit|int|○|取得できるファイル数を制限するときに、その件数を指定できる。例)30|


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
    <td>検索結果数</td>
    <td colspan="2" text-align="center">count</td>
    <td>int</td>
    <td>-</td>
    <td>検索結果のファイル数</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">file</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検索にヒットしたファイルの情報を持つオブジェクト(DConnectMessage*)の配列</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan="6"></td>
    <td >path</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイル名を含めたファイルの存在するパス。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >mimeType</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイルのマイムタイプ</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >fileType</td>
    <td>int</td>
    <td>-</td>
    <td>ファイルの種別<br><br>0: ファイル<br>1: ディレクトリ</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >fileName</td>
    <td>NSString*</td>
    <td>-</td>
    <td>ファイルの名前</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >updateDate</td>
    <td>NSString*</td>
    <td>-</td>
    <td>更新時間RFC 3339</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >fileSize</td>
    <td>int</td>
    <td>-</td>
    <td>ファイルのサイズ。単位はbyte。</td>
  </tr>
</table>
## <a name="file_remove">File Remove API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|File Remove API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、ファイルパスで指定したテキストや画像、音声、動画（リソースも含む）またはディレクトリを削除する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|	
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|remove|
|パス|path|NSString*|-|削除するファイルのパスと名前を指定する。ディレクトリのみの指定の場合は、そのディレクトリに存在するファイルをすべて削除する。|


### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="file_make_directory">Make Directory API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Make Directory API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、ディレクトリの作成要求を渡す。
ディレクトリまでのパスが階層になっている場合には、途中のディレクトリも再帰的に作成する。


### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル名|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|mkdir|
|パス|path|NSString*|-|作成するディレクトリのパス|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="file_remove_directory">Remove Directory API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Remove Directory API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、ディレクトリの削除要求を渡す。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|	
|プロファイル|profile|NSString*|-|file|
|取得対象属性|attribute|NSString*|-|mkdir|
|パス|path|NSString*|-|削除するディレクトリのパス|
|強制削除フラグ|force|BOOL|○|trueが指定された場合には、空ではないディレクトリも削除する。falseが指定された場合には、空でないディレクトリは削除できない。省略された場合には、falseと同じ動作となる。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
