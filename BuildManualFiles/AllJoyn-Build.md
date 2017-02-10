
## 目次
* [1. Buildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
   * [3.1. DCoonectSDKのImport](#section3.1)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. アプリ側での設定](#section6)

## <a name="section1">1. Buildに必要なパッケージ</a>
iOS AllJoynプラグインのBuildに必要なパッケージは以下の通りです。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceAllJoyn|iOS AllJoynデバイスプラグイン。|

### <a name="section1.2"> 1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|AllJoyn Core SDK for iOS|iOS端末からAllJoyn機器にアクセスするためのAPIを提供するSDK。|

##### AllJoyn 15.04の場合
1）<a href="https://allseenalliance.org/framework/download">AllJoyn公式ダウンロードページ</a>より、iOS AllJoyn SDKをダウンロードする。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image12.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image12.png" border="0" width="480" alt="" />
    </a>
</div>
 
2)ダウンロードした/build/darwinディレクトリを/dConnectDevicePlugin/dConnectDeviceAllJoyn/deps/AllJoyn直下にコピーする。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image13.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image13.png" border="0" width="540" alt="" />
    </a>
</div>

3)CocoaPodsコマンドをインストールする。

4)OpenSSLのaファイルをビルドするために、ターミナルにて以下のディレクトリに移動する。

```
cd {DeviceConnect-iOSが配置されているディレクトリ}/dConnectDevicePlugin/dConnectDeviceAllJoyn/deps/CocoaPods
```

pod installを実行する。

```
pod install
```

以下のディレクトリにlibcrypto.aとlibssl.aが生成されれば成功。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image14.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image14.png" border="0" width="480" alt="" />
    </a>
</div>


## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるため、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image1.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image1.png" border="0" width="180" alt="" />
    </a>
</div>

Workspaceの名称と保存場所は特に問いません。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image2.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image2.png" border="0" width="180" alt="" />
    </a>
</div>

<div>
    <a href="BuildManualFiles/img_AllJoyn/image3.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image3.png" border="0" width="530" alt="" />
    </a>
</div>

## <a name="section3">3. プロジェクトのImport</a>
### <a name="section3.1">3.1.  DCoonectSDKのImport</a>
「iOS AllJoynのBuildに必要なパッケージ」で挙げた物のBuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。

まず、Finder上のDConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportします。<br>
正しくImportされた場合、ナビゲーターにDConnectSDKプロジェクトのファイル一式が表示されます。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image4.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image4.png" border="0" width="240" alt="" />
    </a>
    <a href="BuildManualFiles/img_AllJoyn/image5.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image5.png" border="0" width="240" alt="" />
    </a>
</div>

そしてDConnectSDKと同じ手順で他のプロジェクトファイル（.xcodeproj拡張子）をWorkspaceにImportします。最終的に、必要となる全てのプロジェクトのファイル一式がナビゲーターに表示されれば完了です。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image6.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image6.png" border="0" width="200" alt="" />
    </a>
</div>

## <a name="section4">4. 必要なパッケージのBuild</a>
「プロジェクトのImport」で必要なパッケージをBuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、WorkspaceにBuildターゲットという物が追加されます。<br>
必要なパッケージの内、どれをBuildするかを選択するのに今回使うのがBuildターゲットとなります。<br>
必要なパッケージの間にはBuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってBuildしなければなりません。<br>
Buildの依存関係を解決する形でのBuildターゲットのBuild順序は以下の様になります。<br>

1. DConnectSDK_framework
2. DConnectSDK_resources
3. DCMDevicePluginSDK
4. dConnectDeviceAllJoyn_framework
5. dConnectDeviceAllJoyn_resources

そして作業しているXcodeのWorkspace内でのBuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のBuildターゲット一覧から対象のBuildターゲットを選択する事でBuildターゲットの切り替えを行う事ができます。

<div>
    <a href="BuildManualFiles/img_AllJoyn/image7.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image7.png" border="0" width="280" alt="" />
    </a>
</div>

<div>
    <a href="BuildManualFiles/img_AllJoyn/image8.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image8.png" border="0" width="280" alt="" />
    </a>
</div>

あとは先ほど示したBuildターゲットの順序でBuildを行う。Buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。

また、各プロジェクトにはDebugとReleaseというBuild設定が有る。Debug Build設定は開発段階のデバッグに適したパッケージのBuildを行い、Release Build設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのBuildを行います。<br>
このDebugやReleaseのBuild設定を切り替える方法だが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。<br>
更にBuildターゲットの各種Build情報を表示させるが、Buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のBuildターゲットであるDConnectSDK_frameworkを選択し各種Build設定を表示します。<br>

<div>
    <a href="BuildManualFiles/img_AllJoyn/image9.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image9.png" border="0" width="151" alt="" />
    </a>
</div> 

<div>
    <a href="BuildManualFiles/img_AllJoyn/image10.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image10.png" border="0" width="203" alt="" />
    </a>
</div>

BuildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたBuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。<br>
そのスクリプトの内、CONFIGURATION Build環境変数を”Debug”なり”Release”なりに設定する事でDebug・Release Buildを切り替える事ができます（何も設定されていない場合はDebug Buildになります）。<br>

<div>
    <a href="BuildManualFiles/img_AllJoyn/image11.png" target="_blank">
        <img src="BuildManualFiles/img_AllJoyn/image11.png" border="0" width="600" alt="" />
    </a>
</div>

## <a name="section5">5. Buildされたパッケージの確認</a>
DConnectSDKなど、Importしたのプロジェクトが入ったディレクトリの下に、必要に応じて以下の名称のディレクトリが生成されます。

1. build

そして、このディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がBuildされています。<br>
Buildに失敗する場合は設定ミスの可能性があるので確認してください。

DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/DConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/DConnectSDK_resources.bundle

DCMDevicePluginSDK

- （Release時）build/Release-framework/DCMDevicePluginSDK.framework
- （Debug時）build/Debug-framework/DCMDevicePluginSDK.framework

iOS AllJoynプラグイン

- （Release時）build/Release-framework/dConnectDeviceAllJoyn.framework
- （Debug時）build/Debug-framework/dConnectDeviceAllJoyn.framework
- （Release時）build/Release-resources/dConnectDeviceAllJoyn_resources.bundle
- （Debug時）build/Debug-resources/dConnectDeviceAllJoyn_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのBuildターゲットで設定します。

## <a name="section6">6. アプリ側での設定</a>
dConnectDeviceAllJoynをアプリ側で使用する場合は、LLVM C++標準ライブラリとリンクする必要があります。そのため、Build SettingsのOther Linker Flagsに『-lc++』を追加してください。

- Other Linker Flags（例）
	- -ObjC
	- -all_load
	- -lsqlite3
	- -lc++
