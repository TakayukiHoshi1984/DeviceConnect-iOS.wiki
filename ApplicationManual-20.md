# 1. はじめに
本ドキュメントは、Device Connect と連携するUIアプリの作成について網羅するチュートリアルです。<br>
読者がiOSそしてObjective-Cに関する一般的な知識を保持している事を前提に解説していきます。

なお、下記に関する知識のある読者を対象とし、これらの解説は省略します。

- Objective-C
- Xcode
- CocoaPods
- Swagger

# 2. プロジェクト作成

# 3. Device Connect を使用する準備
##### Podfile

```
source 'https://github.com/CocoaPods/Specs.git'
source 'https://github.com/DeviceConnect/DeviceConnect-PodSpecs.git'

platform :ios, '9.0'

xcodeproj 'SampleApp'

target 'SampleApp' do
    pod 'DeviceConnectHostPlugin', '~> 2.1.0'
end

post_install do |installer|
    installer.pods_project.build_configurations.each do |configuration|
        installer.pods_project.build_settings(configuration.name)['ONLY_ACTIVE_ARCH'] = 'NO'
    end
end
```

```
$ pod install
```

Info.plist

|Key|操作|
|:--|:--|
| NSAppleMusicUsageDescription |端末のメディアを再生できます。|
| NSCameraUsageDescription |写真を撮影します。|
| NSMicrophoneUsageDescription|電話をかけます。|

# 4. Device Connect Manager の起動

```objective-c
[[DConnectManager sharedManager] start];
```

## 4.1. 起動設定
DConnectManager から DConnectSettings を取得して、設定を行うことができます。

```objective-c
DConnectManager *manager = [DConnectManager sharedManager];
DConnectSettings *settings = manager.settings;
settings.useLocalOAuth = YES;
settings.useExternalIP = YES;
```

settings.useExternalIP を YESに設定した場合には、外部からのアクセスが行えます。<br>
以下のようにCURLコマンドを実行して

```
curl  -X GET \
      -H 'Origin: localhost' \
      http://192.168.xxx.xxx:4035/gotapi/availability
```

```
{
    "result" : 0,
    "version" : "1.0"
}
```

# 5. アプリケーション認可

```
typedef void (^AuthorizationBlock)(NSString*, NSString*);

- (NSString *) getBundleId {
    NSBundle *bundle = [NSBundle mainBundle];
    NSString *bid = [bundle bundleIdentifier];
    return bid;
}

- (void) authorization:(AuthorizationBlock)block {
    __weak typeof(self) weakSelf = self;
    
    DConnectRequestMessage *request = [DConnectRequestMessage new];
    [request setAction: DConnectMessageActionTypeGet];
    [request setProfile: @"authorization"];
    [request setAttribute:@"grant"];
    [request setOrigin:[self getBundleId]];
    
    DConnectManager *mgr = [DConnectManager sharedManager];
    [mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
        if (response != nil) {
            if ([response result] == DConnectMessageResultTypeOk) {
                NSString *clientId = [response stringForKey:@"clientId"];
                [weakSelf getAccessToken:clientId block:block];
            } else {
                NSLog(@"%@", [response stringForKey:@"errorMessage"]);
                block(nil, nil);
            }
        }
    }];
}

- (void) getAccessToken:(NSString *)clientId block:(AuthorizationBlock)block {
    DConnectRequestMessage *request = [DConnectRequestMessage new];
    [request setAction: DConnectMessageActionTypeGet];
    [request setProfile: @"authorization"];
    [request setAttribute:@"accessToken"];
    [request setOrigin:[self getBundleId]];
    [request setString:clientId forKey:@"clientId"];
    [request setString:@"SampleApp" forKey:@"applicationName"];
    [request setString:@"vibration,light,deviceOrientation,serviceDiscovery,serviceInformation" forKey:@"scope"];
    
    DConnectManager *mgr = [DConnectManager sharedManager];
    [mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
        if (response != nil) {
            if ([response result] == DConnectMessageResultTypeOk) {
                NSString *accessToken = [response stringForKey:@"accessToken"];
                block(clientId, accessToken);
            } else {
                NSLog(@"%@", [response stringForKey:@"errorMessage"]);
                block(nil, nil);
            }
        }
    }];
}

```

# 6. サービスの探索

```objective-c
- (void) serviceDiscovery {
    DConnectRequestMessage *request = [DConnectRequestMessage new];
    [request setAction: DConnectMessageActionTypeGet];
    [request setProfile: @"serviceDiscovery"];
    [request setOrigin:[self getBundleId]];
    [request setAccessToken:self.accessToken];
    
    DConnectManager *mgr = [DConnectManager sharedManager];
    [mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
        if (response != nil) {
            if ([response result] == DConnectMessageResultTypeOk) {
                DConnectArray *services = [response arrayForKey:@"services"];
                for (int i = 0; i < services.count; i++) {
                    DConnectMessage *message = [services messageAtIndex:i];
                    NSLog(@"%@", [message stringForKey:@"name"]);
                }
            } else {
                NSLog(@"%@", [response stringForKey:@"errorMessage"]);
            }
        }
    }];
}
```

# 7. Hostを操作
## 7.1. ライト

```objective-c
- (void) lightOn:(NSString *)serviceId {
    DConnectRequestMessage *request = [DConnectRequestMessage new];
    [request setAction: DConnectMessageActionTypePost];
    [request setProfile: @"light"];
    [request setOrigin:[self getBundleId]];
    [request setAccessToken:self.accessToken];
    [request setServiceId:serviceId];

    DConnectManager *mgr = [DConnectManager sharedManager];
    [mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
        if (response != nil) {
            if ([response result] == DConnectMessageResultTypeOk) {
            } else {
                NSLog(@"%@", [response stringForKey:@"errorMessage"]);
            }
        }
    }];
}
```

```objective-c
- (void) lightOff:(NSString *)serviceId {
    DConnectRequestMessage *request = [DConnectRequestMessage new];
    [request setAction: DConnectMessageActionTypeDelete];
    [request setProfile: @"light"];
    [request setOrigin:[self getBundleId]];
    [request setAccessToken:self.accessToken];
    [request setServiceId:serviceId];
    
    DConnectManager *mgr = [DConnectManager sharedManager];
    [mgr sendRequest: request callback:^(DConnectResponseMessage *response) {
        if (response != nil) {
            if ([response result] == DConnectMessageResultTypeOk) {
            } else {
                NSLog(@"%@", [response stringForKey:@"errorMessage"]);
            }
        }
    }];
}
```

## 7.2. 加速度センサー

