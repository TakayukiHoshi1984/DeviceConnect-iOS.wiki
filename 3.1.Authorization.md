
## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Authorization Create Client API](#authorization_create_client)      |クライアントを作成する。|
|[Authorization Create Access Token API](#authorization_access_token)|アクセストークンを作成する。|

## 機能概要
Local OAuthのクライアントを操作する機能を提供するAPI。

## 参考API
OMA Generic Open Terminal API ver 1.0

##  <a name="authorization_create_client">Authorization Create Client API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Client API|2.0.0|同期I/F|

### 概要
Device Connect ManagerにLocal OAuthを行うためのクライアントの作成要求を行う。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|アクション|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|authorization|
|アトリビュート|attribute|NSString*|-|grant|
|パッケージ名|origin|NSString*|-|アプリをユニークに識別するための値。iOSアプリの場合にはBundle identifierを指定する。|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|属性値|clientId|NSString*|-|クライアントを識別するためのID.|

##  <a name="authorization_access_token">Authorization Create Access Token API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Access Token API|2.0.0|同期I/F|

### 概要
Device Connect ManagerにLocal OAuthを行うためのアクセストークンの作成要求を行う。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|authorization|
|取得対象属性|attribute|NSString*|-|accesstoken|
|クライアントID|clientId|NSString*|-|Authorization Create Client APIで取得したclientIdを使用する。|
|スコープ|scope|NSString*|-|使用するプロファイルの一覧をカンマ区切りで定義する。<br>例)"file,notification,vibration"|
|アプリケーション名|applicationName|NSString*|-|承認確認画面に表示するアプリケーション名を指定する。<br>例:「Twitterイベントプラグイン」と指定した場合は、「TwitterイベントプラグインがdConnectにアクセスする許可をしますか？」と確認メッセージが表示される。|

### レスポンス
<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>処理結果</td>
    <td colspan="2" text-align="left">result</td>
    <td>int</td>
    <td>0: 正常応答<br>0以外: 異常応答</td>
  </tr>
  <tr>
    <td>アクセストークン</td>
    <td colspan="2" text-align="left">accessToken</td>
    <td>NSString*</td>
    <td>アクセストークン。<br>各プロファイルにアクセスする場合に必要になる。</td>
  </tr>
  <tr>
    <td>スコープ配列</td>
    <td colspan="2" text-align="left">scopes</td>
    <td>Bundle[]</td>
    <td>スコープの有効期限一覧を格納する配列</td>
  </tr>
  <tr>
    <td>スコープ</td>
    <td rowspan="2"></td>
    <td text-align="right">scope</td>
    <td>NSString*</td>
    <td>スコープのプロファイル名。</td>
  </tr>
  <tr>
    <td>スコープの有効期限</td>
    <td text-align="right">expirePeriod</td>
    <td>long</td>
    <td>アクセストークンの有効期限。スコープ毎に設定されている。
アクセストークンが作成されてから使用できる間の時間(秒)を返す。
この時間を過ぎるとアクセストークンが使用できなくなる。</td>
  </tr>
  <tr>
    <td>失効日時</td>
    <td colspan="2" text-align="left">expire</td>
    <td>long</td>
    <td>スコープ毎のアクセストークンの失効時刻のうち、直近の時刻(UNIX時間)。</td>
  </tr>

</table>
