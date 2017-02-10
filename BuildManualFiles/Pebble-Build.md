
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

## <a name="section1">1. Buildに必要なパッケージ</a>
iOS PebbleプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDevicePebble|iOS Pebbleデバイスプラグイン。|
|pebbleKit.framework|Pebbleのライブラリ。|
|PebbleVendor.framework|Pebbleのライブラリ。|

## <a name="section2">2. Xcode側の準備</a>
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。

<div>
    <a href="BuildManualFiles/img_Pebble/image1.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image1.png" border="0" width="200" ¥alt="" />
    </a>
</div>
Workspaceの名称と保存場所は特に問いません。

<div>
    <a href="BuildManualFiles/img_Pebble/image2.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image2.png" border="0" width="234" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Pebble/image3.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image3.png" border="0" width="530" alt="" />
    </a>
</div>

## <a name="section3">3. プロジェクトのImport</a>
「iOS PebbleのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。

まず、Finder上のdConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportする。

正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。
<div>
    <a href="BuildManualFiles/img_Pebble/image4.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image4.png" border="0" width="280" alt="" />
    </a>
    <a href="BuildManualFiles/img_Pebble/image5.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image5.png" border="0" width="280" alt="" />
    </a>
</div>

そしてdConnectSDKと同じ手順でiOS Pebbleデバイスプラグインのプロジェクトファイル「dConnectDevicePebble.xcodeproj」をWorkspaceにImportします。

最終的にdConnectSDKとiOS Pebbleデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。

<div>
    <a href="BuildManualFiles/img_Pebble/image6.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image6.png" border="0" width="265" alt="" />
    </a>
</div>


## <a name="section4"> 4. 必要なパッケージのbuild</a>
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。

必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。<br>
必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければなりません。

buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. DConnectSDK_resources
3. dConnectDevicePebble_framework
4. dConnectDevicePebble_resources

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。

<div>
    <a href="BuildManualFiles/img_Pebble/image7.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image7.png" border="0" width="326" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Pebble/image8.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image8.png" border="0" width="280" alt="" />
    </a>
</div>

あとは先ほど示したbuildターゲットのbuild順序でbuildを行います。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。

また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debug Build設定は開発段階のデバッグに適したパッケージのbuildを行い、Release Build設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行います。

このDebugやReleaseのbuild設定を切り替える方法は、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。

更にbuildターゲットの各種build情報を表示させますが、buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のbuildターゲットであるDConnectSDK_frameworkを選択し各種build設定を表示します。

<div>
    <a href="BuildManualFiles/img_Pebble/image9.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image9.png" border="0" width="151" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Pebble/image10.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image10.png" border="0" width="203" alt="" />
    </a>
</div>

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示する。

そのスクリプトの内、CONFIGURATION Build環境変数を”Debug”なり”Release”なりに設定する事でDebug・Release Buildを切り替える事ができます（何も設定されていない場合はDebug Buildになります）。<br>

<div>
    <a href="BuildManualFiles/img_Pebble/image11.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image11.png" border="0" width="320" alt="" />
    </a>
</div>

## <a name="section5">5. Buildされたパッケージの確認</a>
DConnectSDKとiOS Pebbleデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. build

そして、DConnectSDKやiOS Pebbleデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされている。

buildに失敗する場合は設定ミスの可能性があるので確認してください。<br>

##### DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/dConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/dConnectSDK_resources.bundle

##### iOS Pebbleデバイスプラグイン

- （Release時）build/Release-framework/dConnectDevicePebble.framework
- （Debug時）build/Debug-framework/dConnectDevicePebble.framework
- （Release時）build/Release-framework/dConnectDevicePebble_resources.bundle
- （Debug時）build/Debug-framework/dConnectDevicePebble_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。<br>

また、上記の物に加え、Pebbleデバイスプラグイン直下にある、下記のフレームワークもbuildターゲットで設定します。<br>

##### iOS PebbleSDK

- pebbleKit.framework
- pebbleVendor.framework


##  <a name="section6">6. PebbleAppのbuildと、iOS Pebble への登録</a>
###  <a name="section6_1">6.1 iOSの設定</a>
AppleStore からダウンロードした Pebble アプリにて、開発用の設定を行う必要がある。Pebble にプログラムをインストールする前に、Pebble アプリで必要な設定を行います。

PebbleAppは、ターミナル上でbuildします。
<div>
    <a href="BuildManualFiles/img_Pebble/image12.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image12.png" border="0" width="240" alt="" />
    </a>
</div>
iOSの画面にあるPebbleをタップ
<div>
    <a href="BuildManualFiles/img_Pebble/image13.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image13.png" border="0" width="240" alt="" />
    </a>
</div>
DeveloperModeを有効化
<div>
    <a href="BuildManualFiles/img_Pebble/image14.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image14.png" border="0" width="240" alt="" />
    </a>
</div>
MY PEBBLEをタップ
<div>
    <a href="BuildManualFiles/img_Pebble/image15.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image15.png" border="0" width="240" alt="" />
    </a>
</div>
DEVELOPERをタップ
<div>
    <a href="BuildManualFiles/img_Pebble/image16.png" target="_blank">
        <img src="BuildManualFiles/img_Pebble/image16.png" border="0" width="240" alt="" />
    </a>
</div>
Enabledを有効化

PebbleAppのbuildについては、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.1.Pebble)を参照してください。

##  <a name="section7">7. 通信プログラム作成時の注意点</a>
###  <a name="section7_1">7.1 通信プログラム作成上の注意 (iOS側)</a>
sendAppMessagesLaunch にて Pebble 側のアプリケーションを立ち上げた直後1秒程度は安定した通信ができません。
