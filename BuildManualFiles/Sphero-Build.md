## 目次
* [1. Buildに必要なパッケージ](#section1)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. アプリ側での設定](#section6)

## <a name="section1">1. Buildに必要なパッケージ
iOS SpheroプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceSphero|iOS Spheroデバイスプラグイン。|
|DCMDevicePluginSDK|共通化された拡張プロファイルを持つライブラリ。|

## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。<br>

<a href="img_Sphero/image1.png" target="_blank">
<img src="img_Sphero/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="img_Sphero/image2.png" target="_blank">
<img src="img_Sphero/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="img_Sphero/image3.png" target="_blank">
<img src="img_Sphero/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>

## <a name="section3">3. プロジェクトのImport
「iOS SpheroのBuildに必要なパッケージ」で挙げた物のBuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。<br>
<br>
まず、Finder上のdConnectSDKのプロジェクトファイル「DConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportします。正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。<br>
<a href="img_Sphero/image4.png" target="_blank">
<img src="img_Sphero/image4.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="img_Sphero/image5.png" target="_blank">
<img src="img_Sphero/image5.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>
そしてdConnectSDKと同じ手順でiOS Spheroデバイスプラグインのプロジェクトファイル「dConnectDeviceSphero.xcodeproj」とDCMDevicePluginSDKのプロジェクトファイル「DCMDevicePluginSDK.xcodeproj」をWorkspaceにImportします。最終的にdConnectSDKとiOS Spheroデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。<br>
<br>
 <a href="img_Sphero/image6.png" target="_blank">
<img src="img_Sphero/image6.png" border="0"
 width="259" height="376" alt="" /></a><br>
<br>

## <a name="section4"> 4. 必要なパッケージのBuild
 「プロジェクトのImport」で必要なパッケージをBuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、WorkspaceにBuildターゲットという物が追加されます。必要なパッケージの内、どれをBuildするかを選択するのに今回使うのがBuildターゲットとなります。<br>
必要なパッケージの間にはBuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってBuildしなければなりません。Buildの依存関係を解決する形でのBuildターゲットのBuild順序は以下の様になります。<br>

1. DConnectSDK_framework
2. DConnectSDK_resources
3. DCMDevicePluginSDK
4. dConnectDeviceSphero_framework
5. dConnectDeviceSphero_resources

<br>
  そして作業しているXcodeのWorkspace内でのBuildターゲットの切り替え方法だが、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のBuildターゲット一覧から対象のBuildターゲットを選択する事でBuildターゲットの切り替えを行う事がでます。

<br>
 <a href="img_Sphero/image7.png" target="_blank">
<img src="img_Sphero/image7.png" border="0"
 width="326" height="80" alt="" /></a><br>
<br>
<br>
 <a href="img_Sphero/image8.png" target="_blank">
<img src="img_Sphero/image8.png" border="0"
 width="468" height="344" alt="" /></a><br>
<br>
あとは先ほど示したBuildターゲットのBuild順序でBuildを行います。Buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。<br>
<br>
  また、各プロジェクトにはDebugとReleaseというBuild設定があります。DebugBuild設定は開発段階のデバッグに適したパッケージのBuildを行い、ReleaseBuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのBuildを行います。<br>
このDebugやReleaseのBuild設定を切り替える方法だが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。<br>
更にBuildターゲットの各種Build情報を表示させますが、Buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のBuildターゲットであるDConnectSDK_frameworkを選択し各種Build設定を表示します。 <br>
<br>

<a href="img_Sphero/image9.png" target="_blank">
<img src="img_Sphero/image9.png" border="0"
 width="151" height="184" alt="" /></a><br>
<a href="img_Sphero/image10.png" target="_blank">
<img src="img_Sphero/image10.png" border="0"
 width="203" height="184" alt="" /></a><br>


BuildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたBuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。そのスクリプトの内、CONFIGURATIONBUILD環境変数を”Debug”なり”Release”なりに設定する事でDebug・ReleaseBuildを切り替える事ができます（何も設定されていない場合はDebugBuildになります）。<br>

<a href="img_Sphero/image11.png" target="_blank">
<img src="img_Sphero/image11.png" border="0"
 width="474" height="273" alt="" /></a><br>

## <a name="section5">5. Buildされたパッケージの確認
DConnectSDKとiOS Spheroデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. build

そして、DConnectSDKやiOS Spheroデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がBuildされています。Buildに失敗する場合は設定ミスの可能性があるので確認してください。<br>
<br>

DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/DConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/DConnectSDK_resources.bundle
<br>

DCMDevicePluginSDK

- （Release時）build/Release-framework/DCMDevicePluginSDK.framework
- （Debug時）build/Debug-framework/DCMDevicePluginSDK.framework

<br>

iOS Spheroデバイスプラグイン

- （Release時）build/Release-framework/dConnectDeviceSphero.framework
- （Debug時）build/Debug-framework/dConnectDeviceSphero.framework
- （Release時）build/Release-resources/dConnectDeviceSphero_resources.bundle
- （Debug時）build/Debug-resources/dConnectDeviceSphero_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのBuildターゲットで設定します。

## <a name="section6">6. アプリ側での設定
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

<a href="img_Sphero/image12.png" target="_blank">
<img src="img_Sphero/image12.png" border="0"
 width="557" height="37" alt="" /></a><br>
