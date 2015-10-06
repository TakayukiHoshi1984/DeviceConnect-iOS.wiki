
## 目次
* [1. Buildに必要なパッケージ](#section1)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. PebbleAppのbuildと、iOS Pebbleへの登録](#section6)
	* [6.1. iOSの設定](#section6_1)
* [7. 通信プログラム作成時の注意点](#section7)
	* [7.1 通信プログラム作成上の注意 (iOS側)](#section7_1)

## <a name="section1">1. Buildに必要なパッケージ
iOS PebbleプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDevicePebble|iOS Pebbleデバイスプラグイン。|
|pebbleKit.framework|Pebbleのライブラリ。|
|PebbleVendor.framework|Pebbleのライブラリ。|

## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。

<br>

<a href="img_Pebble/image1.png" target="_blank">
<img src="img_Pebble/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="img_Pebble/image2.png" target="_blank">
<img src="img_Pebble/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="img_Pebble/image3.png" target="_blank">
<img src="img_Pebble/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>


## <a name="section3">3. プロジェクトのImport
「iOS PebbleのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。<br>
<br>
まず、Finder上のdConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportする。正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。<br>
<a href="img_Pebble/image4.png" target="_blank">
<img src="img_Pebble/image4.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="img_Pebble/image5.png" target="_blank">
<img src="img_Pebble/image5.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>

そしてdConnectSDKと同じ手順でiOS Pebbleデバイスプラグインのプロジェクトファイル「dConnectDevicePebble.xcodeproj」をWorkspaceにImportします。最終的にdConnectSDKとiOS Pebbleデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<br>
 <a href="img_Pebble/image6.png" target="_blank">
<img src="img_Pebble/image6.png" border="0"
 width="265" height="376" alt="" /></a><br>
<br>


## <a name="section4"> 4. 必要なパッケージのbuild
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。
必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければなりません。buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. DConnectSDK_resources
3. dConnectDevicePebble_framework
4. dConnectDevicePebble_resources

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。

<br>
 <a href="img_Pebble/image7.png" target="_blank">
<img src="img_Pebble/image7.png" border="0"
 width="326" height="80" alt="" /></a><br>
<br>
<br>
 <a href="img_Pebble/image8.png" target="_blank">
<img src="img_Pebble/image8.png" border="0"
 width="468" height="344" alt="" /></a><br>
<br>

あとは先ほど示したbuildターゲットのbuild順序でbuildを行います。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。<br>
<br>
また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debugbuild設定は開発段階のデバッグに適したパッケージのbuildを行い、Releasebuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行います。
このDebugやReleaseのbuild設定を切り替える方法は、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。
更にbuildターゲットの各種build情報を表示させますが、buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のbuildターゲットであるDConnectSDK_frameworkを選択し各種build設定を表示します。<br>
<br>

<a href="img_Pebble/image9.png" target="_blank">
<img src="img_Pebble/image9.png" border="0"
 width="151" height="184" alt="" /></a><br>
<a href="img_Pebble/image10.png" target="_blank">
<img src="img_Pebble/image10.png" border="0"
 width="203" height="184" alt="" /></a><br>

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示する。そのスクリプトの内、CONFIGURATIONBuild環境変数を”Debug”なり”Release”なりに設定する事でDebug・ReleaseBuildを切り替える事ができます（何も設定されていない場合はDebugBuildになります）。<br>

<a href="img_Pebble/image11.png" target="_blank">
<img src="img_Pebble/image11.png" border="0"
 width="480" height="273" alt="" /></a><br>


## <a name="section5">5. Buildされたパッケージの確認
DConnectSDKとiOS Pebbleデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。<br>
<br>

1. build

そして、DConnectSDKやiOS Pebbleデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされている。buildに失敗する場合は設定ミスの可能性があるので確認してください。<br>

DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/dConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/dConnectSDK_resources.bundle

iOS Pebbleデバイスプラグイン

- （Release時）build/Release-framework/dConnectDevicePebble.framework
- （Debug時）build/Debug-framework/dConnectDevicePebble.framework
- （Release時）build/Release-framework/dConnectDevicePebble_resources.bundle
- （Debug時）build/Debug-framework/dConnectDevicePebble_resources.bundle

<br>
アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。<br>

また、上記の物に加え、Pebbleデバイスプラグイン直下にある、下記のフレームワークもbuildターゲットで設定します。<br>

iOS PebbleSDK

- pebbleKit.framework
- pebbleVendor.framework


##  <a name="section6">6. PebbleAppのbuildと、iOS Pebble への登録
###  <a name="section6_1">6.1 iOSの設定
AppleStore からダウンロードした Pebble アプリにて、開発用の設定を行う必要がある。Pebble にプログラムをインストールする前に、Pebble アプリで必要な設定を行います。
PebbleAppは、ターミナル上でbuildします。
<br>
<a href="img_Pebble/image12.png" target="_blank">
<img src="img_Pebble/image12.png" border="0"
 width="320" height="563" alt="" /></a><br>
 iOSの画面にあるPebbleをタップ
<br>
<a href="img_Pebble/image13.png" target="_blank">
<img src="img_Pebble/image13.png" border="0"
 width="320" height="563" alt="" /></a><br>
 DeveloperModeを有効化
<br>
<a href="img_Pebble/image14.png" target="_blank">
<img src="img_Pebble/image14.png" border="0"
 width="320" height="563" alt="" /></a><br>
 MY PEBBLEをタップ
<br>
<a href="img_Pebble/image15.png" target="_blank">
<img src="img_Pebble/image15.png" border="0"
 width="320" height="563" alt="" /></a><br>
DEVELOPERをタップ
<br>
<a href="img_Pebble/image16.png" target="_blank">
<img src="img_Pebble/image16.png" border="0"
 width="320" height="563" alt="" /></a><br>
Enabledを有効化

 PebbleAppのbuildについては、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.1.Pebble)を参照してください。


##  <a name="section7">7. 通信プログラム作成時の注意点
###  <a name="section7_1">7.1 通信プログラム作成上の注意 (iOS側)
sendAppMessagesLaunch にて Pebble 側のアプリケーションを立ち上げた直後1秒程度は安定した通信ができません。
