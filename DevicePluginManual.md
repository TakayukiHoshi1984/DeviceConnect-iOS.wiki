

## 目次
* [1.はじめに](#section1)
* [2. DeviceConnectについて](#section2)
* [3.前準備](#section3)
* [4.Get Started](#section4)
  * [4.1 開発用ワークスペースのチェック](#section4.1)
  * [4.2 ビルドからデモアプリ起動まで](#section4.2)
  * [4.3 ExampleDevicePluginの説明](#section4.3)
    * [4.3.1 ディレクトリ構造](#section4.3.1)
    * [4.3.2 Classesディレクトリ](#section4.3.2)
      * [4.3.2.1 ExampleBatteryProfile](#section4.3.2.1)
      * [4.3.2.2 ExampleDevicePlugin](#section4.3.2.2)
* [5. デバイスプラグイン開発用プロジェクトの作り方](#section5)
* [6. 多言語化](#section6)

## <a name="section1">1. はじめに<br>
本ドキュメントは、DeviceConnect API 1.0を用いてiOSデバイスプラグインを開発する方法について解説しています。<br>
iOSそしてObjective-Cに関する一般的な知識を保持している事を前提に解説していきます。<br>

## <a name="section2">2. DeviceConnectについて<br>
DeviceConnectとは、RESTfulコンセプトを用いて通信先への命令送信や、通信元と通信先の間でのデータ送受信を可能とするプロトコルです。<br>
各処理にはProfileという形でURIが割り振られ、そのURIに対しHTTPでアクセスしたり、AndroidやiOSなどのプラットフォーム毎に定められたメッセージ通信プロトコルでアクセスしたりする事で処理を行います。<br>

またDeviceConnectにおけるデバイスプラグインとは、DeviceConnectプロトコルに従って作られた処理のリクエストメッセージを受け取って解釈し、実デバイスに対し適切な処理を行わせ、得られた結果をDeviceConnectに従ったレスポンスメッセージとして返却する様な、デバイスとのやり取りを実質的に担うモジュールとなります。<br>

## <a name="section3">3. 前準備
[まず事前にiOS版DeviceConnect一式をダウンロードしてください。](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/DevicePluginTutorial.zip)<br>
DeviceConnect一式が入ったディレクトリで、このチュートリアルで特に取り扱う物は以下になります。<br>

1. dConnectSDK/dConnectSDKForIOS
2. dConnectDevicePlugin
3. DeviceConnectTutorial

1つめのdConnectSDKForIOSには、デバイスプラグインやアプリで必要となるdConnectSDKのフレームワーク（.framework拡張子ファイル）や、最終的にアプリでリソースとして同梱する必要のあるdConnectSDKのバンドル（.bundle拡張子ファイル）をビルドする為のXcodeプロジェクトが入っています。<br>
2つめのdConnectDevicePluginには各種デバイスに対応したデバイスプラグインのXcodeプロジェクトが入っています。<br>
そして3つめのdConnectTutorialには次節「Get Started」で使う開発用ワークスペースのサンプルが入っています。<br>

このチュートリアルを終える頃にはデバイスプラグイン作成、そして簡単なDeviceConnect対応アプリの作成方法に関する知識が身に付くはずです。<br>
もしお手元にdConnectDevicePlugin以下にあるデバイスプラグインの対応デバイスがあるのでしたら、DeviceConnect対応アプリでデバイスに様々な処理を行わせてみるのも楽しいかもしれません。<br>
そしてDeviceConnectプロトコルのコンセプトを理解し、様々なデバイスとプログラムスキルに恵まれた方々は是非、新たなDeviceConnect対応アプリ、そしてDeviceConnectデバイスプラグインの開発に挑戦してみてください。<br>

## <a name="section4">4. Get Started<br>

デバイスプラグイン、そして簡単なDeviceConnect対応アプリを作成・開発するための環境を1から整えるのは簡単な作業ではありません。<br>
そのため、まずは既に出来上がった作成・開発環境の見本から触れてみてください。<br>
そうすることでデバイスプラグイン開発における最終的な終着点、作成・開発を行う為に必要な物事とは何かを掴めるはずです。<br>

### <a name="section4.1">4.1. 開発用ワークスペースのチェック
第2節で挙げたDeviceConnectTutorialには開発用ワークスペースのサンプルが入っています。<br>
まずXcodeワークスペースであるDeviceConnectDev.xcworkspaceを開いてください。<br>
開くと以下の様にExampleDevicePluginそしてDevicePluginUIDemoプロジェクトが既にプロジェクトナビゲーターに追加されているのが確認できる筈です。<br>

ExampleDevicePluginはこのチュートリアルで取り扱うことになるデバイスプラグイン見本であり、DevicePluginUIDemoはそのデバイスプラグイン見本がどう機能するのかチェックする為の簡単なアプリです。<br>

<a href="img_DevicePluginManual/image1.png" target="_blank">
<img src="img_DevicePluginManual/image1.png" border="0"
 width="500" height="297" alt="" /></a><br>

### <a name="section4.2">4.2. ビルドからデモアプリ起動まで<br>
DConnectSDKのフレームワークやバンドルは既に同梱してあり、各プロジェクトで既に参照済みとなっています。<br>
ここでやる事はExampleDevicePluginそしてDevicePluginUIDemoプロジェクトの必要な各ビルドターゲットのビルドです。<br>
ビルドに際して各ビルドターゲットの依存関係を解決する必要がありますが、既にその対処は済ませてあります。<br>そして依存関係を解決する順番でのビルドは以下の様になります。<br>

1. ExampleDevicePlugin_framework
2. ExampleDevicePluginResources
3. DevicePluginUIDemo

ExampleDevicePluginはデバイスと連携させることなく、SystemやService Discoveryを含む各種DeviceConnectプロファイルのモックアップとして準備されています。<br>
デバイスプラグインの開発を行う際はこれらモックアップ実装を足がかりにすることをお勧めします。<br>

それでは上記の順番でビルドターゲットをビルドし、最後にDevicePluginUIDemoをシミュレーターで実行してみてください。<br>

アプリを起動すると以下のような画面が表示されます。<br>

<a href="img_DevicePluginManual/image2.png" target="_blank">
<img src="img_DevicePluginManual/image2.png" border="0"
 width="300" height="533" alt="" /></a><br>

次に「Perform Network Service Discovery」を押すことによってデバイスプラグインの検索を行います。<br>
このデモアプリではExampleDevicePluginが見つかるはずですので、以下のように「No device」の部分にExampleDevicePluginのデバイス名が表示されます。<br>

<a href="img_DevicePluginManual/image3.png" target="_blank">
<img src="img_DevicePluginManual/image3.png" border="0"
 width="300" height="533" alt="" /></a><br>

この状態で「Open Settings view」を押すとデバイスプラグインで作成した設定画面が起動します。<br>
設定画面では、デバイスプラグインとスマートフォンの接続設定を記述する画面となります。<br>
ユーザがシームレスにDeviceConnectを使ってデバイスプラグインを利用できる様な、デバイスとの接続方法や接続処理などを正しく、解りやすく行える内容を記述してください。<br>

<a href="img_DevicePluginManual/image4.png" target="_blank">
<img src="img_DevicePluginManual/image4.png" border="0"
 width="300" height="533" alt="" /></a><br>

このアプリではDeviceConnectのセキュリティ機構であるLocal OAuth認証を必要とする場面、例えばVibrationでデバイスを振動させたり、Settingsで日時変更をしたりなどのユーザ認証が必要な場面を用意していません。<br>
更に詳細なアプリ作成、Local OAuth認証の使い方を知りたい場合は、HTML5/Android/iOSアプリチュートリアルを参照してください。<br>

### <a name="section4.3">4.3. ExampleDevicePluginの説明<br>
ここでは、ExampleDevicePluginの構成について簡単に説明します。<br>

#### <a name="section4.3.1">4.3.1. ディレクトリ構造<br>
<a href="img_DevicePluginManual/image5.png" target="_blank">
<img src="img_DevicePluginManual/image5.png" border="0"
 width="500" height="371" alt="" /></a><br>

基本、デバイスプラグインはframeworkとして作成されるため、「Resources」と「Classes」と「Headers」フォルダを作成してください。<br>
詳しい説明は、iOSにおけるFrameworkの作成の仕方について調べてください。<br>
　「公開するヘッダー」は、デバイスプラグインが拡張プロファイルという独自に定義したプロファイルを公開する場合にヘッダーファイルを配置します。<br>
DeviceConnectでは、「DConnectProfile」を継承することによって独自のプロファイルを作成することが出来ます。<br>
この資料では標準で用意されているプロファイルではない、独自の「拡張プロファイル」の作り方については割愛します。<br>

#### <a name="section4.3.2">4.3.2. Classesディレクトリ<br>
Classesディレクトリには、作成するデバイスプラグインのソースコードがおかれています。<br>
例えば、デバイスプラグインが実現する機能である各種プロファイルのmファイル、それらプロファイルを登録するデバイスプラグインのmファイル、そして設定画面UIやその他の画面UIを制御する機能を持つmファイルを配置したりします。<br>
　基本的に、Classesディレクトリ内ではディレクトリの制限は特にありませんので各自わかりやすいように配置してみてください。<br>

##### <a name="section4.3.2.1">4.3.2.1 ExampleBatteryProfile
ここで、バッテリーの機能を提供するプロファイル実装であるExampleBatteryProfileの仕組みを見てみましょう。<br>
基本的な仕組みはAndroidなどプラットフォームを問わず同じで、プラグインを継承し用意されているメソッドをオーバライドすることによってデバイスプラグインの機能を実現します。<br>
DeviceConnectの標準プロファイルであるBatteryやDeviceOrientationなどのモック実装が用意されているので、必要なプロファイルがあれば各自そのプロファイルを実装したクラスを再利用して役立ててください。<br>

```objectivec

#import "ExampleBatteryProfile.h"
@implementation ExampleBatteryProfile

-(instancetype)init
{
    self = [super init];
    if (self) {
        self.delegate = self;
    }
    return self;
}

#pragma mark - DConnectBatteryProfileDelegate

-(BOOL)profile:(DConnectBatteryProfile *)profile didReceiveGetAllRequest:(DConnectRequestMessage *)request
    response:(DConnectResponseMessage *)response serviceId:{NSString *)serviceId
{
    [response setResult:DConnectMessageResultTypeOk];

    return YES;
}

-(BOOL)profile:(DConnectBatteryProfile *)profile didReceiveGetLevelRequest:(DConnectRequestMessage *)request
    response:(DConnectResponseMessage *)response serviceId:(NSString *)serviceId
{
    [response setResult:DConnectMessageResultTypeOk];

    return YES;
}

@end

````

##### <a name="section4.3.2.2">4.3.2.2 ExampleDevicePlugin<br>
ExampleDevicePluginは、DConnectDevicePluginを継承しており、そのmファイルの中のinitメソッドの中で以下のようにaddProfileすることによって必要なプロファイルを追加することができます。<br>
プロファイルを実装した際、addProfileメソッドで登録を行わない限りDeviceConnectでそのプロファイルが認識されませんので気をつけてください。<br>

```objectivec
@implementation ExampleDevicePlugin

-(instancetype)init {
    self = [super init];

    if(self){
        self.mServiceId = @"example_device_id";

        [self addProfile:[ExampleSystemProfile new]];
        [self addProfile:[ExampleServiceDiscoveryProfile new]];

        [self addProfile:[ExampleBatteryProfile new]];
        [self addProfile:[ExampleConnectProfile new]];
        [self addProfile:[ExampleDeviceOrientationProfile new]];
        [self addProfile:[ExampleFileDescriptorProfile new]];
        [self addProfile:[ExampleFileProfile new]];
        [self addProfile:[ExampleMediaPlayerProfile new]];
        [self addProfile:[ExampleMediaStreamRecodingProfile new]];
        [self addProfile:[ExamplePhoneProfile new]];
        [self addProfile:[ExampleProximityProfile new]];
        [self addProfile:[ExampleSettingsProfile new]];
        [self addProfile:[ExampleVibrationProfile new]];
        [self addProfile:[ExampleVibrationProfile new]];

        [self addProfile:[DConnectServiceInformationProfile new]];
    }

    return self;
}
````

## <a name="section5">5. デバイスプラグイン開発用プロジェクトの作り方
デバイスプラグインは、Framework(Cocoa Touch Static Library)として作成します。<br>

<a href="img_DevicePluginManual/image8.png" target="_blank">
<img src="img_DevicePluginManual/image8.png" border="0"
 width="500" height="339" alt="" /></a><br>

開発を行う上で、Workspaceに追加する場合は、プロジェクトの新規作成時のオプションでプロジェクトの追加先Workspaceを選択するか、xcodeprojファイルを以下の様にWorkspaceにドラッグアンドドロップします。<br>
余談ですが、Xcodeプロジェクトは同時に2つのプロジェクトやワークスペースから変更できないようになっているので、Workspace側で作業する前にWorkspaceに追加されているプロジェクトを別ウィンドウで開いている際は、それら別ウィンドウを全て閉じてください。<br>

<a href="img_DevicePluginManual/image9.png" target="_blank">
<img src="img_DevicePluginManual/image9.png" border="0"
 width="500" height="188" alt="" /></a><br>

ResourcesやClassesといったディレクトリの作成の仕方などは、Frameworkとしての作成の仕方と同じですので、このマニュアルでは解説を割愛します。<br>
　デバイスプラグインは、Frameworkとして作成しますが、設定画面などのResourcesディレクトリにあるファイルに関してはBundleファイルとしてUIアプリに同梱します。<br>
Bundleに関してもiOSの基本的な知識になりますので、このマニュアルでは解説を割愛します。<br>
　
## <a name="section6">6. 多言語化
デバイスプラグイン側でプラグイン名などの文字列やUIを多言語化する場合は、Resourcesファイルに各言語の文字列を定義したLocalizable.stringsファイルを作成したり、各言語用にローカライズされた設定画面用UIのStoryboardを作成したりして、それらを同梱したBundleファイルを用意、アプリ側で状況に応じて読み込むようにしてください。<br>
　デバイスプラグインで用意した特定言語のリソースが利用されるには、UIアプリ側も同じ言語で多言語化されていなければなりませんので注意してください。<br>
