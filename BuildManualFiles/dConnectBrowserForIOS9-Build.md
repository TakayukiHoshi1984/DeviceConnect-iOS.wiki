

## 目次
* [1. Buildに必要なパッケージ](#section1)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 外部ライブラリのImport](#section4)
* [5. 独自のAppGroupIdを使用する場合](#section5)
	* [5.1 dConnectBrowserForIOS9](#section5_1)
	* [5.2 BookmarkShare](#section5_2)
	* [5.3 BookmarkDBFramework](#section5_3)
* [6. 必要なパッケージのBuild](#section5)

## <a name="section1">1. Buildに必要なパッケージ
iOS dConnectBrowserForIOS9のBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectBrowserForIOS9|iOS9対応版DeviceConnect用ブラウザ。|

**※必要なデバイスプラグインのライブラリなどについては、各デバイスプラグインのBuildマニュアルを参照したください。**

## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。
DeviceConnect.xcworkspaceを使用すれば必要ありませんが、独自にビルドを行う場合は、DeviceConnect.xcworkspaceから各プロジェクトの参照を削除してください。<br>
<a href="img_dConnectBrowserForIOS9/image1.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="img_dConnectBrowserForIOS9/image2.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="img_dConnectBrowserForIOS9/image3.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>

## <a name="section3">3. プロジェクトのImport
「iOS dConnectBrowserForIOS9のBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。基本的に、ただ実行するだけであれば、以下のようなディレクトリ構造でdConnectBrowserForIOS9.xcodeprojファイルをWorkspace上にドラッグアンドドロップするだけで構いません。その場合、ディレクトリ構造がGitHubからCloneしたときのままの状態であることに注意してください。つまり、以下のようなディレクトリ構造になっている必要があります。その理由として、dConnectBrowserForIOS9から、各デバイスプラグインのframwork&bundleまで相対的なパス指定が行われているためです。
<br>
<a href="img_dConnectBrowserForIOS9/image4.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image4.png" border="0"
 width="457" height="429" alt="" /></a><br>

dConnectBrowserForIOS9は、デバイスプラグインのFrameworkとbundleを各デバイスプラグインのbinというディレクトリに格納されているframeworkファイルとbundleファイルを参照してください。そのため、各デバイスプラグインに更新があった場合は、buildディレクトリに生成されるframeworkやbundleをbinフォルダにコピーしなければ更新があったファイルが参照されないため、注意してください。<br>
 <a href="img_dConnectBrowserForIOS9/image5.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image5.png" border="0"
 width="443" height="209" alt="" /></a><br>
<br>


そして、dConnectBrowserForIOS9.xcodeprojファイルをworkspaceにドラッグアンドドロップしてください。基本的には、dConnectBrowserForIOS9のプロジェクトファイルのみでも動作するが、DConnectSDKや各デバイスプラグインを一緒に編集したいといった場合は、以下のような手順でインポートを行ってください。<br>
<a href="img_dConnectBrowserForIOS9/image6.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image6.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="img_dConnectBrowserForIOS9/image7.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image7.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>

そしてdConnectSDKと同じ手順でiOS dConnectBrowserForIOS9デバイスプラグインのプロジェクトファイル「dConnectBrowserForIOS9.xcodeproj」をWorkspaceにImportしてください。最終的にdConnectSDKとiOS dConnectBrowserForIOS9デバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<br>
<br>
 <a href="img_dConnectBrowserForIOS9/image8.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image8.png" border="0"
 width="259" height="152" alt="" /></a><br>
<br>

## <a name="section4">4. 外部ライブラリのImport

下記のページにて、所定の手順に従い、ライブラリをダウンロードしてください。

<a href="https://github.com/zootreeves/Objective-C-HMTL-Parser">https://github.com/zootreeves/Objective-C-HMTL-Parser</a>

dConnectBrowserForIOS9プロジェクトの以下の場所にObjective-C-HMTL-Parser内のソースコードをコピーします。

```
{レポジトリフォルダ}dConnectSDK/dConnectBrowserForIOS9/dConnectBrowserForIOS9/libs/Objective-C-HMTL-Parser/
```

以上により、外部SDKへの依存関係が解決されます。

## <a name="section5">6. 独自のAppGroupIdを使用する場合
　独自のAppGroupIdを使用する場合は、以下の三箇所を独自のAppGroupIdに修正する必要がある。
　
### <a name="section5_1">5.1 dConnectBrowserForIOS9
<a href="img_dConnectBrowserForIOS9/image13.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image13.png" border="0"
 width="515" height="321" alt="" /></a><br>
 
 まずは、dConnectBrowserForIOS9のTARGETから、Capabilitiesを選択し、App Groupsを確認します。
 その箇所に、独自に作成したAppGroupIdが表示されていると思いますので、そちらを選択してください。
 
### <a name="section5_2">5.2 BookmarkShare
<a href="img_dConnectBrowserForIOS9/image14.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image14.png" border="0"
 width="515" height="321" alt="" /></a><br>
 
 次に、BookmarkShareのTARGETから、Capabilitiesを選択し、App Groupsを確認します。
 その箇所に、独自に作成したAppGroupIdが表示されていると思いますので、そちらを選択してください。

### <a name="section5_3">5.3 BookmarkDBFramework
次に、BookmarkDBFrameworkのGHDataManager.mというファイルを開いてください。
そのファイルの、303行目に独自のAppGroupIdを設定してください。

```
- (NSURL *)applicationDocumentsDirectory
{
    return [[NSFileManager defaultManager] containerURLForSecurityApplicationGroupIdentifier:@"group.com.deviceconnect.dConnectBrowserForIOS9"];
}
```

以上により、独自のAppGroupIDによる動作を行うことができます。

## <a name="section6">6. 必要なパッケージのbuild
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。<br>
　各デバイスプラグインのbuildについては、各デバイスプラグインのbuildマニュアルを参照してください。<br>
<br>
dConnectBrowserForIOS9<br>
<br>
そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法は、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。<br>
<br>
あとは先ほど示したbuildターゲットのbuild順序でbuildを行います。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。<br>
dConnectBrowserForIOS9では、App Groupsを使用しますので、Provisioningに含めておくのを忘れないでください。
３つのスキーマがあり、以下の順番でbuildしてください。<br>
<br>

* 1.BookmarkDBFramework:ExtensionとBrowser共通ライブラリ
* 2.dConnectBrowserForIOS9:ブラウザ
* 3.BookmarkShare:ブックマーク共有用Extension

<a href="img_dConnectBrowserForIOS9/image11.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image11.png" border="0"
 width="321" height="41" alt="" /></a><br>
<a href="img_dConnectBrowserForIOS9/image9.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image9.png" border="0"
 width="475" height="150" alt="" /></a><br>
<a href="img_dConnectBrowserForIOS9/image10.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image10.png" border="0"
 width="490" height="229" alt="" /></a><br>
<a href="img_dConnectBrowserForIOS9/image12.png" target="_blank">
<img src="img_dConnectBrowserForIOS9/image12.png" border="0"
 width="321" height="41" alt="" /></a><br>

また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debugbuild設定は開発段階のデバッグに適したパッケージのbuildを行い、Releasebuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行い、エラーが発生しなければiOSの実機上でdConnectBrowserForIOS9のアプリが実行されます。
