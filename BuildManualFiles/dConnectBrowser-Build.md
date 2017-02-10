

## 目次
* [1. Buildに必要なパッケージ](#section1)
* [2. Xcode側の準備](#section2)
* [3. プロジェクトのImport](#section3)
* [4. 必要なパッケージのBuild](#section4)

## <a name="section1">1. Buildに必要なパッケージ
iOS DConnectBrowserプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectBrowser|iOS版DeviceConnect用ブラウザ。|

**※必要なデバイスプラグインのライブラリなどについては、各デバイスプラグインのBuildマニュアルを参照したください。**

## <a name="section2">2. Xcode側の準備
iOS DeviceConnectでは複数のXcodeプロジェクトが関わってくるので、それらプロジェクトを一元管理する為の共同作業スペースとしてXcodeのWorkspaceを用意します。<br>
<a href="BuildManualFiles/img_dConnectBrowser/image1.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image1.png" border="0"
 width="263" height="556" alt="" /></a><br>
Workspaceの名称と保存場所は特に問いません。<br>
<a href="BuildManualFiles/img_dConnectBrowser/image2.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image2.png" border="0"
 width="234" height="218" alt="" /></a><br>
<a href="BuildManualFiles/img_dConnectBrowser/image3.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image3.png" border="0"
 width="530" height="294" alt="" /></a><br>

## <a name="section3">3. プロジェクトのImport
「iOS DConnectBrowserのBuildに必要なパッケージ」で挙げた物のbuildを行う為にまずWorkspaceに「必要なパッケージ」のXcodeプロジェクトをImportする必要があります。基本的に、ただ実行するだけであれば、以下のようなディレクトリ構造でdConnectBrowser.xcodeprojファイルをWorkspace上にドラッグアンドドロップするだけで構いません。その場合、ディレクトリ構造がGitHubからCloneしたときのままの状態であることに注意してください。<br>つまり、以下のようなディレクトリ構造になっている必要があります。その理由として、dConnectBrowserから、各デバイスプラグインのframwork&bundleまで相対的なパス指定が行われているためです。
<br>
<a href="BuildManualFiles/img_dConnectBrowser/image4.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image4.png" border="0"
 width="457" height="429" alt="" /></a><br>

dConnectBrowserは、デバイスプラグインのFrameworkとbundleを各デバイスプラグインのbinというディレクトリに格納されているframeworkファイルとbundleファイルを参照してください。そのため、各デバイスプラグインに更新があった場合は、buildディレクトリに生成されるframeworkやbundleをbinフォルダにコピーしなければ更新があったファイルが参照されないため、注意してください。<br>
 <a href="BuildManualFiles/img_dConnectBrowser/image5.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image5.png" border="0"
 width="443" height="209" alt="" /></a><br>
<br>


そして、dConnectBrowser.xcodeprojファイルをworkspaceにドラッグアンドドロップしてください。基本的には、dConnectBrowserのプロジェクトファイルのみでも動作するが、DConnectSDKや各デバイスプラグインを一緒に編集したいといった場合は、以下のような手順でインポートを行ってください。<br>
<a href="BuildManualFiles/img_dConnectBrowser/image6.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image6.png" border="0"
 width="482" height="586" alt="" /></a><br>
 <a href="BuildManualFiles/img_dConnectBrowser/image7.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image7.png" border="0"
 width="482" height="586" alt="" /></a><br>
<br>

そしてdConnectSDKと同じ手順でiOS DConnectBrowserデバイスプラグインのプロジェクトファイル「dConnectBrowser.xcodeproj」をWorkspaceにImportしてください。最終的にdConnectSDKとiOS DConnectBrowserデバイスプラグインのファイル一式がナビゲーターに表示されれば完了です。
<br>
<br>
 <a href="BuildManualFiles/img_dConnectBrowser/image8.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image8.png" border="0"
 width="259" height="152" alt="" /></a><br>
<br>

## <a name="section4">4. 必要なパッケージのbuild
「プロジェクトのImport」で必要なパッケージをbuildする為のプロジェクトをImportしたことで、プロジェクトのファイル一式に加え、Workspaceにbuildターゲットという物が追加されます。必要なパッケージの内、どれをbuildするかを選択するのに今回使うのがbuildターゲットとなります。<br>
　各デバイスプラグインのbuildについては、各デバイスプラグインのbuildマニュアルを参照してください。<br>
<br>
dConnectBrowser<br>
<br>
そして作業しているXcodeのWorkspace内でのbuildターゲットの切り替え方法であるが、Xcodeのウィンドウの左上、RunやStopボタンの右にあるのが現在選択されているターゲットであり、そのターゲットをクリックする事で表示されるWorkspace内のbuildターゲット一覧から対象のbuildターゲットを選択する事でbuildターゲットの切り替えを行う事ができます。<br>
<br>
あとは先ほど示したbuildターゲットのbuild順序でbuildを行います。buildを行うにはRunボタンを押すか、ショートカット⌘+Bを使う等して実行する事ができます。<br>
<br>

<a href="BuildManualFiles/img_dConnectBrowser/image9.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image9.png" border="0"
 width="475" height="150" alt="" /></a><br>
<a href="BuildManualFiles/img_dConnectBrowser/image10.png" target="_blank">
<img src="BuildManualFiles/img_dConnectBrowser/image10.png" border="0"
 width="490" height="229" alt="" /></a><br>

また、各プロジェクトにはDebugとReleaseというbuild設定があります。Debugbuild設定は開発段階のデバッグに適したパッケージのbuildを行い、Releasebuild設定はデバッグ情報を除いて処理速度や成果物のデータサイズが快適化される形式でのパッケージのbuildを行い、エラーが発生しなければiOSの実機上でdConnectBrowserのアプリが実行されます。
