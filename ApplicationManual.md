## 目次
* [1. はじめに](#section1)
* [2. DeviceConnectについて](#section2)
* [3. 用語定義](#section3)
* [4. 事前準備](#section4)
* [5. Get Started](#section5)
  * [5.1. ワークスペースのチェック](#section5.1)
  * [5.2. ビルドからアプリ起動まで](#section5.2)
* [6. UIアプリ側が行なうべき処理](#section6)
* [7. UIアプリを自作するにあたって](#section7)
* [Appendix.A SpheroをUIアプリで使用する場合](#sectionAppA)
* [Appendix.B DICE+をUIアプリで使用する場合](#sectionAppB)
* [Appendix.C PebbleをUIアプリで使用する場合](#sectionAppC)

## <a name="section1">1. はじめに<br>

本ドキュメントは、Device Connectと連携するUIアプリの作成について網羅するチュートリアルです。<br>
読者がiOSそしてObjective-Cに関する一般的な知識を保持している事を前提に解説していきます。<br>

## <a name="section2">2. Device Connectについて
Device Connectとは、RESTfulコンセプトを用いて通信先への命令送信や、通信元と通信先の間でのデータ送受信を可能とするプロトコルです。<br>
各処理にはProfileという形でURIが割り振られ、そのURIに対しHTTPでアクセスしたり、AndroidやiOSなどのプラットフォーム毎に定められたメッセージ通信プロトコルでアクセスしたりする事で処理を行います。<br>

またDevice Connectにおけるデバイスプラグインとは、Device Connectプロトコルに従って作られた処理のリクエストメッセージを受け取って解釈し、実デバイスに対し適切な処理を行わせ、得られた結果をDevice Connectに従ったレスポンスメッセージとして返却する様な、デバイスとのやり取りを実質的に担うモジュールとなります。<br>

## <a name="section3">3. 用語定義<br>
本ドキュメントで扱う用語について記載します。

|用語|意味|
|:--|:--|
|UIアプリ|Device Connectが提供する機能を、UIを使ってユーザーに提供することを目的として作られたアプリケーションの総称。|
|標準プロファイル|Device Connectにおいて機能別に定義されたAPI群のカテゴリー。例えば下記のような標準プロファイルが存在します。<br>・Service Discovery: 稼働しているDevice Connectデバイスプラグインによって検知された、デバイスプラグイン対応周辺機器の一覧を取得します。<br>・Vibration: デバイスプラグイン対応周辺機器の振動機能を提供します。|

## <a name="section4">4. 事前準備<br>
[まず事前にiOS版Device Connect一式をダウンロードしてください。](https://github.com/DeviceConnect/DeviceConnect-iOS/wiki/NativeAppTutorial.zip)
Device Connect一式が入ったディレクトリで、このチュートリアルで特に取り扱う物は以下の通りです。

1. dConnectSDK/dConnectSDKForIOS
2. dConnectDevicePlugin
3. NativeAppTutorial

1つめのdConnectSDKForIOSには、デバイスプラグインやUIアプリで必要となるdConnectSDKのフレームワーク（.framework拡張子ファイル）や、最終的にアプリでリソースとして同梱する必要のあるdConnectSDKのバンドル（.bundle拡張子ファイル）をビルドする為のXcodeプロジェクトが入っています。<br>
2つめのdConnectDevicePluginには各種デバイスに対応したデバイスプラグインのXcodeプロジェクトが入っています。<br>
そして3つめのNativeAppTutorialには次節「Get Started」で使うUIアプリXcodeプロジェクトのサンプルが入っています。<br>

そしてチュートリアルの最後でカバーする、デバイスプラグインを用いてiOSデバイスの加速度情報を取得するパートではiOS実機が必要となります。<br>
iOS実機へのアプリ転送はAppleの開発者登録が必要となる点にご注意ください。<br>

このチュートリアルを終える頃には簡単なDevice Connect対応UIアプリの作成方法に関する知識が身に付くと思います。<br>
もしお手元にdConnectDevicePlugin以下にあるデバイスプラグインの対応デバイスがあるのでしたら、Device Connect対応UIアプリで対応デバイスに様々な処理を行わせてみると楽しいかもしれません。<br>

## <a name="section5">5. Get Started<br>
Device Connect対応UIアプリを作成・開発するための環境を1から整えるのは簡単な作業ではありません。<br>
そのため、まずは既に出来上がった作成・開発環境の見本から触れていきます。<br>
そうすることでデバイスプラグイン開発における最終的な終着点、作成・開発を行う為に必要な物事とは何かを把握できるでしょう。<br>

### <a name="section5.1">5.1 ワークスペースのチェック<br>
それではNativeAppTutorialのXcodeプロジェクトに何が含まれているのかチェックしてみてください。

<a href="img_ApplicationManual/image1.png" target="_blank">
<img src="img_ApplicationManual/image1.png" border="0"
 width="300" height="509" alt="" /></a><br>

まず、プロジェクトナビゲーターのDeviceConnectUIAppTutorialグループの下にはソースコード「AppDelegate」および「ViewController」、Storyboard「Main」が含まれています。<br>
これらソースが本チュートリアルで扱うUIアプリのUIやロジックを定義することになります。<br>
次に「Frameworks」グループの下を見てみましょう。<br>
iOSでおなじみのフレームワークなどが有る中、「DConnectSDK.framework」や「DConnectSDK_resources.bundle」、そして「dConnectDeviceHost.framework」や「dConnectDeviceHost_resources.bundle」というフレームワークやバンドルがあるはずです。<br>
これらがDevice Connect SDKそしてiOS Hostデバイスプラグインです。<br>
Device Connect SDKはDevice Connectの中核をなす存在で、デバイスプラグインの検知、Local OAuth認証処理、Device ConnectのRESTfulおよびiOS Message APIのリクエスト・レスポンス配送処理などを行います。<br>
iOS HostデバイスプラグインはiOSデバイスの機能をデバイスプラグインとして提供しており、Device Connectのほぼ全ての共通プロファイルを実装しています。<br>

### <a name="section5.2">5.2 ビルドからアプリ起動まで<br>
ビルドや起動の手順について説明しますが、本チュートリアルのUIアプリをビルドして起動するまでに特別な作業は必要ではありません。<br>
ただし一点、このDevice Connect UIアプリは最後にiOS Hostデバイスプラグインを使ってiOS実機の加速度を表示する処理を行うのですが、これは加速度センサーをそもそも有していないiOSシミュレーターで起動させた場合には正常に動作しません。<br>
iOSシミュレーターでUIアプリを起動する際は加速度を取得する箇所でエラーが出るという事に留意して下さい。<br>

それでは、iOS実機もしくはiOSシミュレーターでのUIアプリのビルドおよび起動を実際に行ってみましょう。<br>
XcodeのRunボタンを押してビルドおよび起動を行ってください。順を追って内容を説明します。<br>
<br>
1. まず、Local OAuthという認証機構によってDevice Connectのセキュリティが担保されているのですが、「クライアント登録」ボタンを押してLocal OAuthに対してUIアプリを登録します。<br><a href="img_ApplicationManual/image2.png" target="_blank">
<img src="img_ApplicationManual/image2.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image3.png" target="_blank">
<img src="img_ApplicationManual/image3.png" border="0"
 width="320" height="480" alt="" /></a><br>
2. UIアプリの認可と登録が済んだら、次はアクセストークンの取得を行ってください。<br>
その際、UIアプリが用いようとしているプロファイルをユーザーが認可する為の画面が開くので認可してください。<br>
<a href="img_ApplicationManual/image4.png" target="_blank">
<img src="img_ApplicationManual/image4.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image5.png" target="_blank">
<img src="img_ApplicationManual/image5.png" border="0"
 width="320" height="480" alt="" /></a><br>
3. 「デバイス検索」ボタンを押して共通プロファイルService Discoveryを用いたデバイス検索を行い、UIアプリがインストールされたデバイス（iOS実機やiOSシミュレーターなど）を検出します。<br>
本UIアプリは通知を行うNotificationと、加速度などの取得を行うDevice Orientationの2プロファイルの認可を求めてきます。<br>
認可後に取得できるアクセストークンはUIアプリの身元を証明する情報であり、UIアプリからNotificationやDevice Orientationプロファイルへのアクセスを可能にする情報となります。<br>
<a href="img_ApplicationManual/image6.png" target="_blank">
<img src="img_ApplicationManual/image6.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image7.png" target="_blank">
<img src="img_ApplicationManual/image7.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image8.png" target="_blank">
<img src="img_ApplicationManual/image8.png" border="0"
 width="320" height="480" alt="" /></a><br>
4. アクセストークンを添えてiOS HostデバイスプラグインのNotificationプロファイルにアクセスし、通知ダイアログの表示要求を行います。<br>
この際、iOS Hostデバイスプラグインが用いるプロファイルをユーザーが認可する為の画面が開くので認可してください。<br>
認可をするとiOS HostデバイスプラグイのNotificationプロファイルへ通知ダイアログの表示要求が届き、実際に通知ダイアログが表示されます。<br>
<a href="img_ApplicationManual/image9.png" target="_blank">
<img src="img_ApplicationManual/image9.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image10.png" target="_blank">
<img src="img_ApplicationManual/image10.png" border="0"
 width="320" height="480" alt="" /></a><br>
<a href="img_ApplicationManual/image11.png" target="_blank">
<img src="img_ApplicationManual/image11.png" border="0"
 width="320" height="480" alt="" /></a><br>
 <a href="img_ApplicationManual/image12.png" target="_blank">
<img src="img_ApplicationManual/image12.png" border="0"
 width="320" height="480" alt="" /></a><br>
5. 最後に、アクセストークンを添えてiOS HostデバイスプラグインのDevice Orientationプロファイルにアクセスし、加速度センサーやジャイロセンサーからの情報をイベントとして継続的に受け取る要求をします。<br>
受け取りに成功すると、「acceleration」の箇所にiOSデバイスの加速度がリアルタイムで表示されます。<br>

<a href="img_ApplicationManual/image13.png" target="_blank">
<img src="img_ApplicationManual/image13.png" border="0"
 width="320" height="480" alt="" /></a><br>

上記の5つのプロセスがこのUIアプリの動作となります。<br>
ユーザーにDevice Connect対応UIアプリを提供する際は、なるべくこの5つのプロセスを経る形でDevice Connectへのアクセスを促してください。<br>

では次の節で先述の5つのプロセスを実行するにあたり、UIアプリ側で行っていた処理の解説に移ります。<br>

## <a name="section6">6. UIアプリ側が行なうべき処理<br>

UIアプリが行う事は主に、Device Connect SDKが提供する「Device Connectマネージャー」、Device Connectの中核として処理・管理を行うクラスのインスタンスに対してのリクエスト送信・レスポンス受信、そしてイベント受領用コールバックの指定です。<br>

では、4節で触れた5プロセスのうち第4のプロセスで行ったNotificationプロファイルへのアクセスに関するリクエスト送信・レスポンス受信のコードを見てみましょう。<br>
プロジェクトのViewController.mの関数「- (BOOL)callNotificationAPI:(NSString *)serviceId」のリクエスト生成部分が以下のコードになります。<br>

```objectivec
DConnectRequestMessage *request = [[DConnectRequestMessage alloc]init];
[request setAction: DConnectMessageActionTypePost];
[request setApi: @”gotapi”];
[request setProfile: DConnectNotificationProfileName];
[request setAttribute: DConnectNotificationProfileAttrNotify];
[request setServiceId: serviceId];
[request setAccessToken: _accessToken];

[request setInteger: DConnectNotificationProfileNotificationTypeMail forKey: DConnectNotificationProfileParamType];
[request setString: @"notification message" forKey: DConnectNotificationProfileParamBody];
```

「DConnectRequestMessage」はDevice Connect iOS Message APIでリクエストを送信する際に使われるクラスです。<br>
基本的に、<br>
<br>
1. HTTPのGET・POST・PUT・DELETEのどれを用いるか（setAction）<br>
2. 基本APIは何か（setApi、標準では”gotapi”を指定する）<br>
3. アクセスするプロファイル・インターフェース・アトリビュートは何か（setProfile, setInterface, setAttribute）<br>
4. アクセスするデバイスのIDは何か（setServiceId）<br>
5. アクセストークンは何か（setAccessToken）<br>

を指定します。<br>
その上で各種プロファイルのドキュメントで記述されている通りにパラメータを設定する事でリクエストが完成します（setIntegerやsetStringなど）。<br>
そして最後にリクエストをDevice Connectマネージャーに送信し、レスポンスを受信します。<br>

```objectivec
DConnectManager *mgr = [DConnectManager sharedManager];
[mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
    NSLog(@"mgr request(callback)");
    if (response != nil) {
        NSLog(@" - response is not null");
        NSLog(@" - response - result: %d", [response result]);
        if ([response result] == DConnectMessageResultTypeOk) {
            NSString *notificationId = [response stringForKey: DConnectNotificationProfileParamNotificationId];
            NSLog(@" - response - OK notificationId: %@", notificationId);
            result = YES;
        } else {
            NSLog(@" - response - errorCode: %d", [response errorCode]);
        }
    }

    /* Wait解除 */
    dispatch_semaphore_signal(semaphore);
}];
```

Device Connectマネージャー（DConnectManager）はシングルトンで、それのインスタンスに対してリクエストを渡し、そのリクエストに対するレスポンスをblockで受け取っています。<br>
iOSネイティブアプリからリクエストを送信しパラメータを受信するプロセスはこの様になりますので、リクエストを送信したいプロファイルのAPIに応じてDConnectRequestMessageに設定するパラメータを適切に変更してください。<br>

では次に、4節で触れた5プロセスのうち第5のプロセスで行ったDeviceOrientationプロファイルからリクエスト送信・レスポンス受信のコードを見てみましょう。<br>
プロジェクトのViewController.mの関数「- (IBAction) onDeviceOrientaionEvent: (id)sender」のイベント登録およびイベントメッセージ受領コールバックの設定が以下のコードになります。<br>

```objectivec
[[DConnectEventHelper sharedHelper]registerEventWithRequest: request
                 responseHandler: ^(DConnectResponseMessage *response)
{
    dispatch_async(dispatch_get_main_queue(), ^{
        NSString *message = nil;
        if ([response result] == DConnectMessageResultTypeOk) {
            message = @"処理成功しました。";
        } else {
            message = @"処理失敗しました。";
        }
        [deviceOrientationInfo setText: [NSString stringWithFormat: @"event: %@", message]];
    });
}
                  messageHandler:^(DConnectMessage *message)
{
    dispatch_async(dispatch_get_main_queue(), ^{

        DConnectMessage *orientation = [message messageForKey: DConnectDeviceOrientationProfileParamOrientation];

        DConnectMessage *acceleration = [orientation  messageForKey: DConnectDeviceOrientationProfileParamAcceleration];

        double x = [acceleration doubleForKey: DConnectDeviceOrientationProfileParamX];
        double y = [acceleration doubleForKey: DConnectDeviceOrientationProfileParamY];
        double z = [acceleration doubleForKey: DConnectDeviceOrientationProfileParamZ];

        [deviceOrientationEventInfo setText: [NSString stringWithFormat: @"acceleration: x=%.1lf, y=%.1lf, z=%.1lf", x, y, z]];

    });
}];
```

DConnectEventHelperの関数「-registerEventWithRequest: responseHandler:messageHandler:」がイベント周りの処理を引き受けています。<br>
特に、messageHandler:の引数にするblockは、非同期で送信されてくるイベントメッセージの受け口になるので、イベントメッセージを受け取った際の挙動はそのblockに記述する事になります。<br>

## <a name="section7">7. UIアプリを自作するにあたって<br>
本チュートリアルでは要点だけをかいつまんで説明しました。<br>
そしてDevice Connectには多くのプロファイルが用意されており、また様々なデバイスプラグインも存在しています。<br>
Device Connectはさまざまなデバイスを共通のプロトコルでアクセスできる様にする規格です。<br>
ユーザエクスペリエンスの向上の為にも、開発者の皆様がプロファイル毎の機能やリクエストやレスポンスの詳細に関し、RESTful/iOS Message/Android APIなどのドキュメントに目を通してある程度把握することをお勧めします。<br>
そしてUIアプリの対象とするデバイスの機能に応じ、UIアプリのデザインを変えていくことを推奨します。<br>

## <a name="sectionAppA">Appendix.A SpheroをUIアプリで使用する場合<br>
dConnectDeviceSpheroをアプリ側で使用する場合は、BuildSettingsで以下の項目を設定する必要があります。<br>

* [Architectures]<br>
  * [$(ARCHS_STANDARD_32_BIT)]<br>
* [iOS Deployment Target]<br>
  * [iOS 6.0]<br>
* [Other Linker Flags]<br>
  * [-ObjC]<br>
  * [-lsqlite3]<br>
  * [-all_load]<br>
  * [-lstdc++]<br>
そして、「Supporting Files」フォルダにある「{{アプリ名}}-Info.plist」ファイルに以下のように「Supported external accessory protocols」に「com.orbotix.robotprotocol」属性を追加しなければいけません。<br>

<a href="img_ApplicationManual/image14.png" target="_blank">
<img src="img_ApplicationManual/image14.png" border="0"
 width="515" height="40" alt="" /></a><br>

Spheroは、Spheroのライブラリの他にiOSの以下のライブラリを追加する必要があります。<br>
* [ExteranalAccessory.framework]<br>
* [CoreMotion.framework]<br>

## <a name="sectionAppB">Appendix.B DICE+をUIアプリで使用する場合<br>
dConnectDeviceDice+をアプリ側で使用する場合は、BuildSettingsで以下の項目を設定する必要があります。<br>

* [Other Linker Flags]<br>
  * [-ObjC]<br>
  * [-all_Load]<br>

DICE+は、DICE+のライブラリの他にiOSの以下のライブラリを追加する必要があります。<br>
* [CoreBluetooth.framework]<br>


## <a name="sectionAppC">Appendix.C PebbleをUIアプリで使用する場合<br>
dConnectDevicePebbleをアプリ側で使用する場合は、BuildSettingsで以下の項目を設定する必要があります。<br>
* [Other Linker Flags]<br>
  * [-ObjC]<br>

そして、「Supporting Files」フォルダにある「{{アプリ名}}-Info.plist」アイルに以下のように「Supported external accessory protocols」に「com.getpebble.public」属性を追加しなければいけません。<br>

<a href="img_ApplicationManual/image15.png" target="_blank">
<img src="img_ApplicationManual/image15.png" border="0"
 width="515" height="40" alt="" /></a><br>

Spheroは、Spheroのライブラリの他にiOSに以下のライブラリを追加する必要があります。<br>
* [ExternalAccessory.framework]<br>
* [CoreMotion.framework]<br>
* [CoreBluetooth.framework]<br>
* [Libz.dylib]<br>
* [CFNetwork.framework]<br>
* [MessageUI.framework]<br>
