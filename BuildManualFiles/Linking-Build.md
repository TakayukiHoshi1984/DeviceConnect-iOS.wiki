## 目次
* [1. Buildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
   * [3.1. DCoonectSDKのImport](#section3.1)
   * [3.2. 外部SDKのImport](#section3.2)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. アプリ側での設定](#section6)

## <a name="section1">1. Buildに必要なパッケージ</a>
iOS LinkingデバイスプラグインのBuildに必要なパッケージは以下の通りです。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|DCMDevicePluginSDK|共通化された拡張プロファイルを持つライブラリ。|
|dConnectDeviceLinking|iOS Linkingデバイスプラグインのライブラリやリソース。|

### <a name="section1.2"> 1.2. 外部SDK</a>

|項目|説明|
|:--|:--|
|Linking SDK for iOS|iOS端末からLinkingデバイスにアクセスするためのAPIを提供するSDK。|

## <a name="section2">2. Xcode側の準備</a>
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるため、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。

<div>
    <a href="BuildManualFiles/img_Linking/image01.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image01.png" border="0" width="240" alt="" />
    </a>
</div>

Workspaceの名称と保存場所は特に問いません。

<div>
    <a href="BuildManualFiles/img_Linking/image02.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image02.png" border="0"width="240" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Linking/image03.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image03.png" border="0" width="320" alt="" />
    </a>
</div>

## <a name="section3">3. プロジェクトのImport</a>
### <a name="section3.1">3.1.  DCoonectSDKのImport</a>

「iOS LinkingデバイスプラグインのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。

まず、Finder上のDConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportします。<br>
正しくImportされた場合、ナビゲーターにDConnectSDKプロジェクトのファイル一式が表示されます。

そして、DConnectSDKと同じ手順で DCMDevicePluginSDKのプロジェクトファイル「DCMDevicePluginSDK.xcodeproj」とiOS Linkingデバイスプラグインのプロジェクトファイル「dConnectDeviceLinking.xcodeproj」をWorkspaceにImportします。

最終的にDConnectSDK、DCMDevicePluginSDKとiOS Linkingデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<div>
    <a href="BuildManualFiles/img_Linking/image04.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image04.png" border="0" width="253" alt="" />
    </a>
</div>

### <a name="section3.2">3.2. 外部SDKのImport</a>

下記のページにて、所定の手順に従い、iOS用のSDKをダウンロードしてください。<br>
※開発当時は2.0.0バージョンを使用しています。

<a href="https://linkingiot.com/">・Linkingプロジェクトページ</a>

ダウンロード後、PC上の任意の場所で解凍してください。以下、解凍したフォルダのパスを{Linking SDK}とします。<br>
現在の最新版 (v2.0.0) では、下記のフォルダにSDKのフレームワークが配置されています。

```
{Linking SDK}/Release.zip
```

Release.zipを解凍し、できたReleaseディレクトリごと、{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceLinking/Libsにコピーします。
<div>
    <a href="BuildManualFiles/img_Linking/image05.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image05.png" border="0" width="253" alt="" />
    </a>
</div>

## <a name="section4">4. 必要なパッケージのbuild</a>
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。

必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。

必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければなりません。

buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. DCMDevicePluginSDK_framework
3. dConnectDeviceLinking_framework

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。
<div>
    <a href="BuildManualFiles/img_Linking/image06.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image06.png" border="0" width="326" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Linking/image07.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image07.png" border="0" width="380" alt="" />
    </a>
</div>

あとは先ほど示したbuildターゲットのbuild順序でbuildを行う。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。

また、各プロジェクトにはDebugとReleaseというbuild設定が有る。Debug build設定は開発段階のデバッグに適したパッケージのbuildを行い、Release build設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行います。

このDebugやReleaseのbuild設定を切り替える方法だが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。

更にbuildターゲットの各種build情報を表示させるが、buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のbuildターゲットであるDConnectSDK_frameworkを選択し各種build設定を表示します。

<div>
    <a href="BuildManualFiles/img_Linking/image08.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image08.png" border="0" width="320" alt="" />
    </a>
</div>

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。

そのスクリプトの内、CONFIGURATION 環境変数を”Debug”なり”Release”なりに設定する事でDebug・Release buildを切り替える事ができます（何も設定されていない場合はDebug buildになります）。

<div>
    <a href="BuildManualFiles/img_Linking/image09.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image09.png" border="0" width="480" alt="" />
    </a>
</div>

## <a name="section5">5. buildされたパッケージの確認</a>
DConnectSDKとiOS Linkingデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. bin

そして、DConnectSDKやiOS Linkingデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされています。

buildに失敗する場合は設定ミスの可能性があるので確認してください。

##### DConnectSDK

- bin/DConnectSDK.framework
- bin/DConnectSDK_resources.bundle

##### DCMDevicePluginSDK

- bin/DCMDevicePluginSDK.framework

##### iOS Linkingプラグイン

- bin/dConnectDeviceLinking.framework
- bin/dConnectDeviceLinking_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。
