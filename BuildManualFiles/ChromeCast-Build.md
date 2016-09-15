
## 目次
* [1. Buildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. Application IDの取得](#section6)

## <a name="section1">1. Buildに必要なパッケージ
iOS ChromeCastプラグインのBuildに必要なパッケージは以下の通りになります。
### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceChromeCast|iOS ChromeCastデバイスプラグイン。|

### <a name="section1.2"> 1.2. 外部SDK</a><br>
|項目|説明|
|:--|:--|
|GoogleCast SDK for iOS|iOS端末からChromeCast機器にアクセスするためのAPIを提供するSDK。|

1)CocoaPodsコマンドをインストールする。<br><br>
2)GoogleCastのFrameworkファイルをダウンロードするために、ターミナルにて以下のディレクトリに移動する。<br>

```
cd {DeviceConnect-iOSが配置されているディレクトリ}/dConnectDevicePlugin/dConnectDeviceChromecast/deps/CocoaPods
```

pod installを実行する。

```
pod install
```

3)以下のディレクトリに、GoogleCast.frameworkが生成されていれば成功。

<a href="img_ChromeCast/image12.png" target="_blank">
<img src="img_ChromeCast/image12.png" border="0"
 width="1200" height="200" alt="" /></a><br>
<br>


## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。<br>

<a href="img_ChromeCast/image1.png" target="_blank">
<img src="img_ChromeCast/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="img_ChromeCast/image2.png" target="_blank">
<img src="img_ChromeCast/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="img_ChromeCast/image3.png" target="_blank">
<img src="img_ChromeCast/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>


## <a name="section3">3. プロジェクトのImport
「iOS ChromeCastのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。<br>
<br>
まず、Finder上のdConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportしてください。正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。<br>
<a href="img_ChromeCast/image4.png" target="_blank">
<img src="img_ChromeCast/image4.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="img_ChromeCast/image5.png" target="_blank">
<img src="img_ChromeCast/image5.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>

そしてdConnectSDKと同じ手順でiOS ChromeCastデバイスプラグインのプロジェクトファイル「dConnectDeviceChromecast.xcodeproj」をWorkspaceにImportすること。最終的にdConnectSDKとiOS ChromeCastデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。<br>
<br>
 <a href="img_ChromeCast/image6.png" target="_blank">
<img src="img_ChromeCast/image6.png" border="0"
 width="259" height="376" alt="" /></a><br>
<br>

## <a name="section4">4. 必要なパッケージのbuild
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。<br>
必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければなりません。buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. DConnectSDK_resources
3. dConnectDeviceChromecast_framework
4. dConnectDeviceChromecast_resources

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法であるが、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。

<br>
 <a href="img_ChromeCast/image7.png" target="_blank">
<img src="img_ChromeCast/image7.png" border="0"
 width="326" height="80" alt="" /></a><br>
<br>


あとは先ほど示したbuildターゲットのbuild順序でbuildを行う。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができる。
<br>
 <a href="img_ChromeCast/image8.png" target="_blank">
<img src="img_ChromeCast/image8.png" border="0"
 width="468" height="344" alt="" /></a><br>
<br>
また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debugbuild設定は開発段階のデバッグに適したパッケージのbuildを行い、Releasebuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行います。
このDebugやReleaseのbuild設定を切り替える方法であるが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。<br>
更にbuildターゲットの各種build情報を表示させるのであるが、buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のbuildターゲットであるDConnectSDK_frameworkを選択し各種build設定を表示します。
<br>
<br>

<a href="img_ChromeCast/image9.png" target="_blank">
<img src="img_ChromeCast/image9.png" border="0"
 width="151" height="184" alt="" /></a><br>
<a href="img_ChromeCast/image10.png" target="_blank">
<img src="img_ChromeCast/image10.png" border="0"
 width="203" height="184" alt="" /></a><br>

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。そのスクリプトの内、CONFIGURATIONbuild環境変数を”Debug”なり”Release”なりに設定する事でDebug・Releasebuildを切り替える事ができます（何も設定されていない場合はDebugbuildになります）。
<br>

<a href="img_ChromeCast/image11.png" target="_blank">
<img src="img_ChromeCast/image11.png" border="0"
 width="474" height="273" alt="" /></a><br>

## <a name="section5">5. Buildされたパッケージの確認
DConnectSDKとiOS ChromeCastデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. build

そして、DConnectSDKやiOS ChromeCastデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされます。buildに失敗する場合は設定ミスの可能性があるので確認してください。<br>
<br>
DConnectSDK<br>
* Release時
 * build/Release-framework/DConnectSDK.framework
 * build/Release-resources/DConnectSDK_resources.bundle
* Debug時
 * build/Debug-framework/DConnectSDK.framework
 * build/Debug-resources/DConnectSDK_resources.bundle

iOS ChromeCastデバイスプラグイン<br>
* Release時
 * build/Release-framework/dConnectDeviceChromeCast.framework
 * build/Release-resources/dConnectDeviceChromeCast_resources.bundle
* Debug時
 * build/Debug-framework/dConnectDeviceChromeCast.framework
 * build/Debug-resources/dConnectDeviceChromeCast_resources.bundle


アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。


## <a name="section6">6. Application IDの取得</a>

[ChromeCast Developerサイト](https://developers.google.com/cast/)にて、ChromeCastの開発者登録を行い、ApplicationIDをdConnectDeviceChromeCastのDPCastManager.mに記述する。

```
#import "DPChromecastManager.h"
#import <GoogleCast/GoogleCast.h>
#import "GCIPUtil.h"
#import "HTTPServer.h"

static NSString *const kReceiverAppID = @"[YOUR APPLICATION ID]";
```