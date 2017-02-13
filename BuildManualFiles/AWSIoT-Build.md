## 目次
* [1. Buildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのImport](#section2)
   * [2.1. 外部SDKのImport](#section2.1)
   * [2.2. DCoonectSDKのImport](#section2.2)
* [3. 必要なパッケージのBuild](#section3)
* [4. Buildされたパッケージの確認](#section4)

## <a name="section1">1. Buildに必要なパッケージ</a>
iOS AWSIoTデバイスプラグインのBuildに必要なパッケージは以下の通りです。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceAWSIoT|iOS AWSIoTデバイスプラグインのライブラリやリソース。|

### <a name="section1.2"> 1.2. 外部SDK</a>

|項目|説明|
|:--|:--|
|AWS SDK for iOS|iOS端末からAWSにアクセスするためのAPIを提供するSDK。|

## <a name="section2">2. プロジェクトのImport</a>

### <a name="section2.1">2.1. 外部SDKのImport</a>

1)CocoaPodsコマンドをインストールする。<br><br>
2)AWSのFrameworkファイルをダウンロードするために、ターミナルにて以下のディレクトリに移動する。<br>

```
cd {DeviceConnect-iOSが配置されているディレクトリ}/dConnectDevicePlugin/dConnectDeviceAWSIoT
```

pod installを実行する。

```
pod install
```

dConnectDeviceAWSIoT.xcworkspaceというワークスペースができて入れば成功です。


### <a name="section2.2">2.2.  DCoonectSDKのImport</a>

「iOS AWSIoTデバイスプラグインのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。

まず、Finder上のDConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、Workspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportします。
正しくImportされた場合、ナビゲーターにDConnectSDKプロジェクトのファイル一式が表示されます。

最終的にDConnectSDK、PodsとiOS AWSIoTデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<div>
    <a href="BuildManualFiles/img_AWSIoT/image04.png" target="_blank">
    	<img src="BuildManualFiles/img_AWSIoT/image04.png" border="0" width="480" alt="" />
    </a>
</div>

## <a name="section3">3. 必要なパッケージのbuild</a>
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。

必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。

必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければなりません。

buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. dConnectDeviceAWSIoT_framework

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。

<div>
    <a href="BuildManualFiles/img_AWSIoT/image05.png" target="_blank">
    	<img src="BuildManualFiles/img_AWSIoT/image05.png" border="0" width="326" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_AWSIoT/image06.png" target="_blank">
    	<img src="BuildManualFiles/img_AWSIoT/image06.png" border="0" width="468" alt="" />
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

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。<br>
そのスクリプトの内、CONFIGURATION 環境変数を”Debug”なり”Release”なりに設定する事でDebug・Release buildを切り替える事ができます（何も設定されていない場合はDebug buildになります）。

<div>
    <a href="BuildManualFiles/img_Linking/image09.png" target="_blank">
    	<img src="BuildManualFiles/img_Linking/image09.png" border="0" width="540" alt="" />
    </a>
</div>

## <a name="section4">4. buildされたパッケージの確認</a>
DConnectSDKとiOS AWSIoTデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. bin

そして、DConnectSDKやiOS AWSIoTデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされています。

buildに失敗する場合は設定ミスの可能性があるので確認してください。

DConnectSDK

- bin/DConnectSDK.framework
- bin/DConnectSDK_resources.bundle

iOS AWSIoTプラグイン

- bin/dConnectDeviceAWSIoT.framework
- bin/dConnectDeviceAWSIoT_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。
