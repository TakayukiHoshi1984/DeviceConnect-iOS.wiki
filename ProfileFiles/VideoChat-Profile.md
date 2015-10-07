
## 目次
|API|機能概要|
|:--|:--|
|[VideoChat Get Profile API](#videochat_get_profile)|プロフィール情報を取得する。|
|[VideoChat Update Profile API](#videochat_update_profile)|プロフィール情報を更新する。|
|[VideoChat Get Address API](#videochat_get_address)|接続先のアドレス一覧を取得する。|
|[VideoChat Call API](#videochat_call)|VideoChatの接続を行う。|
|[VideoChat Stop Call API](#videochat_stop_call)|接続中のビデオチャットの切断を行う。|
|[VideoChat Incoming Event API](#videochat_incoming)|他デバイスからの着信イベントを受領する。|
|[VideoChat OnCall Event API](#videochat_oncall)|通話開始イベントを受領する。|
|[VideoChat Hangup Event API](#videochat_hangup)|切断イベントを受領する。|


## 機能概要
スマートデバイスが持つビデオチャット機能を提供する。

## 参考API
なし

## <a name="videochat_get_profile">VideoChat Get Profile API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Profile API|2.0.0|同期I/F|

### 概要
プロフィール情報を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|profile|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|デバイス名|name|NSString*|-|デバイス自身の名前|
|アドレスID|addressId|NSString*|-|デバイス自身のアドレスID|

## <a name="videochat_update_profile">VideoChat Update Profile API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Update Profile API|2.0.0|同期I/F|

### 概要
プロフィール情報を更新する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|profile|
|名前|name|NSString*|-|新規にデバイスに付ける名前|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="videochat_get_address">VideoChat Get Address API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Address API|2.0.0|同期I/F|

### 概要
接続先のアドレス一覧を取得する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionGet|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|address|
|アドレスID|addressId|NSString*|○|指定すると、接続先アドレスに対応する情報のみ取得できる。|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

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
    <td>セッションID</td>
    <td colspan="2" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
    <tr>
    <td>アドレス一覧</td>
    <td colspan="2" text-align="center">addresses</td>
    <td>NSArray*</td>
    <td>-</td>
    <td>アドレスを格納する配列</td>
  </tr>
  <tr>
    <td>デバイス名</td>
    <td rowspan=3></td>
    <td>address</td>
    <td>NSString*</td>
    <td>-</td>
    <td>接続先のデバイス名</td>
  </tr>
  <tr>
    <td>接続先のアドレスID</td>
    <td>addressId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>接続先のアドレス</td>
  </tr>
  <tr>
    <td>状態</td>
    <td>status</td>
    <td>NSString*</td>
    <td>-</td>
    <td>デバイスの状態
        <ul>
            <li>idle: 待機状態</li>
            <li>calling: 発信状態</li>
            <li>talking: 通話状態</li>
        </ul>
    </td>
  </tr>
</table>


## <a name="videochat_call">VideoChat Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Call API|2.0.0|同期I/F|

### 概要
VideoChatの接続を行う。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|call|
|接続先アドレスID|addressId|NSString*|○|接続先のアドレス。<br>addressIdとgroupIdの両方を省略した場合はエラーになる。|
|接続先グループID|groupId|NSString*|○|接続先のグループ。<br>addressIdとgroupIdの両方を省略した場合はエラーになる。|
|映像リソースURI|video|NSString*|○|<ul><li>true: デバイス標準のカメラから取得できる映像を利用する。</li><li>false: 映像リソースを利用しない。</li><li>URI: 指定されたURIにある映像リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|音声リソースURI|audio|NSString*|○|<ul><li>true: デバイス標準のマイクから取得できる映像を利用する。</li><li>false: 音声リソースを利用しない。</li><li>URI: 指定されたURIにある音声リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|


### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="videochat_stop_call">VideoChat Stop Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Stop Call API|2.0.0|同期I/F|

### 概要
接続中のVideoChatの切断を行う。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionDelete|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|call|
|接続先のアドレスID|addressId|NSString*|○|接続先のアドレス。<br>addressIdとgroupIdの両方を省略した場合はエラーになる。|
|接続先のグループID|groupId|NSString*|○|接続先のグループ。<br>addressIdとgroupIdの両方を省略した場合はエラーになる。|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|


### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="videochat_incoming">VideoChat Incoming Event API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Incoming Event API|2.0.0|同期I/F|

### 概要
他デバイスからの着信イベントを受領する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|incoming|
|セッションキー|sessionKey|NSString*|-|セッションキー|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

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
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>incoming</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">incoming</td>
    <td>DConnectMessage</td>
    <td>-</td>
    <td>発信元デバイスの情報を格納したオブジェクト。(Bundle)</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan=3></td>
    <td>name</td>
    <td>NSString*</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>addressId</td>
    <td>NSString*</td>
    <td>○</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>groupId</td>
    <td>NSString*</td>
    <td>○</td>
    <td>発信元デバイスが参加しようとしているグループ。</td>
  </tr>
</table>

## <a name="videochat_oncall">VideoChat OnCall Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat OnCall Event API|2.0.0|同期I/F|

### 概要
通話開始イベントを受領する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|oncall|
|セッションキー|sessionKey|NSString*|-|セッションキー|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|result|int|-|0:正常応答<br>0以外:異常応答|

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
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>oncall</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">oncall</td>
    <td>NSArray*</td>
    <td>-</td>
    <td>通話を開始したデバイスの情報の配列。<br>
    グループチャット開始時は通話相手のデバイスが複数になるので配列になっている。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan=4></td>
    <td>name</td>
    <td>NSString*</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>addressId</td>
    <td>NSString*</td>
    <td>○</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>video</td>
    <td>NSString*</td>
    <td>○</td>
    <td>映像のリソースURI。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>audio</td>
    <td>NSString*</td>
    <td>○</td>
    <td>音声のリソースURI。</td>
  </tr>
</table>

## <a name="videochat_hangup">VideoChat Hangup Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Hangup Event API|2.0.0|同期I/F|

### 概要
切断イベントを受領する。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|NSString*|-|DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象デバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|videochat|
|アトリビュート名|attribute|NSString*|-|hangup|
|セッションキー|sessionKey|NSString*|-|セッションキー|
|コンフィグ|config|NSString*|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|result|int|-|0:正常応答<br>0以外:異常応答|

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
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>hangup</td>
  </tr>
  <tr>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">hangup</td>
    <td>DConnectMessage*</td>
    <td>-</td>
    <td>切断されたデバイスの情報を格納したオブジェクト。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td rowspan=4></td>
    <td>addressId</td>
    <td>NSString*</td>
    <td>○</td>
    <td>切断されたデバイスのアドレス。</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td>groupId</td>
    <td>NSString*</td>
    <td>○</td>
    <td>切断されたデバイスが参加していたグループ。</td>
  </tr>
</table>

