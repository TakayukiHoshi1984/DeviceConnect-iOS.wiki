## 目次
* [1. Buildに必要なパッケージ](#section1)
	* [1.1. Device Connect SDK](#section1_1) 
	* [1.2. 外部SDK](#section1_2) 
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
   * [3.1. DCoonectSDKのImport](#section3.1)
   * [3.2. 外部SDKのImport](#section3.2)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. アプリ側での設定](#section6)

## <a name="section1">1. Buildに必要なパッケージ</a>
iOS SpheroプラグインのBuildに必要なパッケージは以下の通りです。

### <a name="section1_1">1.1. Device Connect SDK</a>
|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceSphero|iOS Spheroデバイスプラグイン。|
|DCMDevicePluginSDK|共通化された拡張プロファイルを持つライブラリ。|

### <a name="section1_2">1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|Sphero SDK|Spheroのライブラリやリソース。|

## <a name="section2">2. Xcode側の準備</a>
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。<br>

<div>
    <a href="BuildManualFiles/img_Sphero/image1.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image1.png" border="0" width="200" alt="" />
    </a>
</div>
Workspaceの名称と保存場所は特に問いません。
<div>
    <a href="BuildManualFiles/img_Sphero/image2.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image2.png" border="0" width="234" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Sphero/image3.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image3.png" border="0" width="530" alt="" />
    </a>
</div>

## <a name="section3">3. プロジェクトのImport</a>
### <a name="section3_1">3.1. DCoonectSDKのImport</a>
「iOS SpheroのBuildに必要なパッケージ」で挙げた物のBuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。

まず、Finder上のdConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportします。

正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。

<div>
    <a href="BuildManualFiles/img_Sphero/image4.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image4.png" border="0" width="280" alt="" />
    </a>
    <a href="BuildManualFiles/img_Sphero/image5.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image5.png" border="0" width="280" alt="" />
    </a>
</div>

そしてdConnectSDKと同じ手順でiOS Spheroデバイスプラグインのプロジェクトファイル「dConnectDeviceSphero.xcodeproj」とDCMDevicePluginSDKのプロジェクトファイル「DCMDevicePluginSDK.xcodeproj」をWorkspaceにImportします。

最終的にdConnectSDKとiOS Spheroデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。

<div>
    <a href="BuildManualFiles/img_Sphero/image6.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image6.png" border="0" width="259" alt="" />
    </a>
</div>

### <a name="section3_2">3.2. Sphero SDKのImport</a>
下記のページにて、所定の手順に従い、iOS用のSDKをダウンロードしてください。<br>
※現在は3.1.122バージョンを使用しています。

<a href="https://github.com/orbotix/Sphero-iOS-SDK">https://github.com/orbotix/Sphero-iOS-SDK</a>

ダウンロード後、PC上の任意の場所に解凍してください。<br>
以下、解凍したフォルダのパスを{SPHERO SDK}とします。

現在の最新版 (v3.1.122) では、下記のフォルダにSDKのソースファイルが配置されています。

```
{SPHERO SDK}/frameworks
```

Spheroプロジェクトにframeworkディレクトリにあるframeworkとbundleファイルをコピーします。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSphero/
```

以上により、外部SDKへの依存関係が解決されます。


## <a name="section4"> 4. 必要なパッケージのBuild</a>
 「プロジェクトのImport」で必要なパッケージをBuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、WorkspaceにBuildターゲットという物が追加されます。
 
必要なパッケージの内、どれをBuildするかを選択するのに今回使うのがBuildターゲットとなります。<br>
必要なパッケージの間にはBuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってBuildしなければなりません。

Buildの依存関係を解決する形でのBuildターゲットのBuild順序は以下の様になります。<br>

1. DConnectSDK_framework
2. DConnectSDK_resources
3. DCMDevicePluginSDK
4. dConnectDeviceSphero_framework
5. dConnectDeviceSphero_resources


そして作業しているXcodeのWorkspace内でのBuildターゲットの切り替え方法だが、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のBuildターゲット一覧から対象のBuildターゲットを選択する事でBuildターゲットの切り替えを行う事がでます。

<div>
    <a href="BuildManualFiles/img_Sphero/image7.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image7.png" border="0" width="326" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Sphero/image8.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image8.png" border="0" width="468" alt="" />
    </a>
</div>

あとは先ほど示したBuildターゲットのBuild順序でBuildを行います。Buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。

また、各プロジェクトにはDebugとReleaseというBuild設定があります。Debug Build設定は開発段階のデバッグに適したパッケージのBuildを行い、Release Build設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのBuildを行います。<br>

このDebugやReleaseのBuild設定を切り替える方法だが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。<br>

更にBuildターゲットの各種Build情報を表示させますが、Buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のBuildターゲットであるDConnectSDK_frameworkを選択し各種Build設定を表示します。 

<div>
    <a href="BuildManualFiles/img_Sphero/image9.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image9.png" border="0" width="151" alt="" />
    </a>
</div>
<div>
    <a href="BuildManualFiles/img_Sphero/image10.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image10.png" border="0" width="203" alt="" />
    </a>
</div>

BuildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたBuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。

そのスクリプトの内、CONFIGURATION BUILD環境変数を”Debug”なり”Release”なりに設定する事でDebug・Release Buildを切り替える事ができます（何も設定されていない場合はDebug Buildになります）。<br>

<div>
    <a href="BuildManualFiles/img_Sphero/image11.png" target="_blank">
    <img src="BuildManualFiles/img_Sphero/image11.png" border="0" width="474" alt="" />
    </a>
</div>

## <a name="section5">5. Buildされたパッケージの確認</a>
DConnectSDKとiOS Spheroデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. build

そして、DConnectSDKやiOS Spheroデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がBuildされています。

Buildに失敗する場合は設定ミスの可能性があるので確認してください。

##### DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/DConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/DConnectSDK_resources.bundle

##### DCMDevicePluginSDK

- （Release時）build/Release-framework/DCMDevicePluginSDK.framework
- （Debug時）build/Debug-framework/DCMDevicePluginSDK.framework

##### iOS Spheroデバイスプラグイン

- （Release時）build/Release-framework/dConnectDeviceSphero.framework
- （Debug時）build/Debug-framework/dConnectDeviceSphero.framework
- （Release時）build/Release-resources/dConnectDeviceSphero_resources.bundle
- （Debug時）build/Debug-resources/dConnectDeviceSphero_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのBuildターゲットで設定します。

## <a name="section6">6. アプリ側での設定</a>
　dConnectDeviceSpheroをアプリ側で使用する場合は、BuildSettingsで以下の項目を設定する必要があります。

- Architectures
	- $(ARCHS_STANDARD_32_BIT)
- iOS Deployment Target
	- iOS 6.0
- Other Linker Flags
	- -ObjC
	- -lsqlite3
	- -all_load
	- -lstdc++

そして、「Supporting Files」フォルダにある「{{アプリ名}}-Info.plist」ファイルに以下のように属性を追加しなければなりません。

<div>
    <a href="BuildManualFiles/img_Sphero/image12.png" target="_blank">
        <img src="BuildManualFiles/img_Sphero/image12.png" border="0" width="557" alt="" />
    </a>
</div>