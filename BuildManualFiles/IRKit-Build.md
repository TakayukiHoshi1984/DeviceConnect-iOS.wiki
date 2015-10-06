
## 目次
* [1. Buildに必要なパッケージ](#section1)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 必要なパッケージのBuild](#section4)
* [5. Buildされたパッケージの確認](#section5)
* [6. IRKitのAPI Keyの取得方法](#section6)

## <a name="section1">1. Buildに必要なパッケージ
iOS IRKitプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|DConnectSDK|dConnectSDKライブラリやリソース。|
|dConnectDeviceIRKit|iOS IRKitデバイスプラグイン。|

## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。<br>
<a href="img_IRKit/image1.png" target="_blank">
<img src="img_IRKit/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="img_IRKit/image2.png" target="_blank">
<img src="img_IRKit/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="img_IRKit/image3.png" target="_blank">
<img src="img_IRKit/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>

## <a name="section3">3. プロジェクトのImport
「iOS IRKitのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまず、Workspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。<br>
<br>
まず、Finder上のdConnectSDKのプロジェクトファイル「dConnectSDK.xcodeproj」を、先ほど用意したWorkspaceのプロジェクトナビゲーターにドラッグ＆ドロップしてプロジェクトをImportすること。正しくImportされた場合、ナビゲーターにdConnectSDKプロジェクトのファイル一式が表示されます。<br>
<a href="img_IRKit/image4.png" target="_blank">
<img src="img_IRKit/image4.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="img_IRKit/image5.png" target="_blank">
<img src="img_IRKit/image5.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>

そしてdConnectSDKと同じ手順でiOS IRKitデバイスプラグインのプロジェクトファイル「dConnectDeviceIRKit.xcodeproj」をWorkspaceにImportする。最終的にdConnectSDKとiOS IRKitデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<br>
<br>
 <a href="img_IRKit/image6.png" target="_blank">
<img src="img_IRKit/image6.png" border="0"
 width="259" height="376" alt="" /></a><br>
<br>


## <a name="section4">4. 必要なパッケージのbuild
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。<br>
必要なパッケージの間にはbuildの依存関係があり、特にDConnectSDKはデバイスプラグインに先立ってbuildしなければならない。buildの依存関係を解決する形でのbuildターゲットのbuild順序は以下の様になります。

1. DConnectSDK_framework
2. DConnectSDK_framework
3. dConnectDeviceIRKit_framework
4. dConnectDeviceIRKit_resources

そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法だが、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。
br>
 <a href="img_IRKit/image7.png" target="_blank">
<img src="img_IRKit/image7.png" border="0"
 width="326" height="80" alt="" /></a><br>
<br>
<br>
 <a href="img_IRKit/image8.png" target="_blank">
<img src="img_IRKit/image8.png" border="0"
 width="468" height="344" alt="" /></a><br>
<br>

あとは先ほど示したbuildターゲットのbuild順序でbuildを行うこと。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。<br>
<br>
また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debugbuild設定は開発段階のデバッグに適したパッケージのbuildを行い、Releasebuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行います。
このDebugやReleaseのbuild設定を切り替える方法だが、DConnectSDKを例に挙げれば、DConnectSDKのプロジェクトファイルを選択し各種プロジェクト情報を表示させます。<br>
更にbuildターゲットの各種build情報を表示させるが、buildターゲットの一覧が非表示の際はその一覧を表示させた上で、フレームワーク（.framework拡張子ファイル）のbuildターゲットであるDConnectSDK_frameworkを選択し各種build設定を表示してください。

<a href="img_IRKit/image9.png" target="_blank">
<img src="img_IRKit/image9.png" border="0"
 width="151" height="184" alt="" /></a><br>
<a href="img_IRKit/image10.png" target="_blank">
<img src="img_IRKit/image10.png" border="0"
 width="203" height="184" alt="" /></a><br>

buildターゲットDConnectSDK_frameworkを選択したらBuild Phaseタブを選択し、表示されたbuildの各フェーズの内、スクリプトを走らせるフェーズを表示します。そのスクリプトの内、CONFIGURATIONbuild環境変数を”Debug”なり”Release”なりに設定する事でDebug・Releasebuildを切り替える事ができます（何も設定されていない場合はDebugbuildになります）。<br>

<a href="img_IRKit/image11.png" target="_blank">
<img src="img_IRKit/image11.png" border="0"
 width="474" height="273" alt="" /></a><br>

## <a name="section5">5. Buildされたパッケージの確認
DConnectSDKとiOS IRKitデバイスプラグインのプロジェクトが入ったディレクトリの下に、必要に応じて以下のような名称のディレクトリが生成されます。

1. build

そして、DConnectSDKやiOS IRKitデバイスプラグイン毎のプロジェクトディレクトリ以下、フレームワーク（.framework拡張子ファイル）やバンドル（.bundle拡張子ファイル）がbuildされます。buildに失敗する場合は設定ミスの可能性があるので確認してください。<br>

DConnectSDK

- （Release時）build/Release-framework/DConnectSDK.framework
- （Debug時）build/Debug-framework/DConnectSDK.framework
- （Release時）build/Release-resources/DConnectSDK_resources.bundle
- （Debug時）build/Debug-resources/DConnectSDK_resources.bundle

iOS IRKitデバイスプラグイン

- （Release時）build/Release-framework/dConnectDeviceIRKit.framework
- （Debug時）build/Debug-framework/dConnectDeviceIRKit.framework
- （Release時）build/Release-resources/dConnectDeviceIRKit_resources.bundle
- （Debug時）build/Debug-resources/dConnectDeviceIRKit_resources.bundle

アプリを開発する際は、上記フレームワークとリンクさせ、バンドルをコピーさせるようにアプリのbuildターゲットで設定します。

## <a name="section6">6. IRKitのAPI Keyの取得方法
IRKitでは、API Keyを取得しなければなりません。<br>
こちらの方法でAPI Keyを取得してください。<br>
[http://getirkit.com/#IRKit-Internet-POST-1-apps](http://getirkit.com/#IRKit-Internet-POST-1-apps)

プロジェクトのResourcesのdConnectDeviceIRKit-Info.plistの以下の部分を書き換える必要があります。
<a href="img_IRKit/image12.png" target="_blank">
<img src="img_IRKit/image12.png" border="0"
 width="754" height="107" alt="" /></a><br>
