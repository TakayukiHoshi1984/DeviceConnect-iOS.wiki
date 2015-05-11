
## 目次
|API|機能概要|
|:--|:--|
|[Body Detection POST API](#body_detect_post)|画像をマルチパートでリクエスト送信しデバイスと通信を行い人体検出処理を行って検出結果を返す。|
|[Hand Detection POST API](#hand_detect_post)|画像をマルチパートでリクエスト送信しデバイスと通信を行い手検出処理を行って検出結果を返す。|
|[Face Detection POST API](#face_detect_post)|画像をマルチパートでリクエスト送信しデバイスと通信 を行い顔検出処理を行って検出結果を返す。|
|[Body Detection EVENT API](#body_detect_event)|デバイスが人体検出したときにイベントを返す。|
|[Hand Detection EVENT API](#hand_detect_event)|デバイスが手検出したときにイベントを返す。|
|[Face Detection EVENT API](#face_detect_event)|デバイスが顔検出したときにイベントを返す。|


## 機能概要
スマートデバイスの人体検出機能を提供するAPI。

## 参考API
なし



## <a name="body_detect_post">Body Detect POST API 

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Body Detect API Post|2.0.0|同期I/F|

### 概要
画像をマルチパートでリクエスト送信しデバイスと通信を行い人体検出処理を行って検出結果を返す。

### リクエスト

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|インターフェース名|interface|NSString*|-|detection|
|取得対象属性|attribute|NSString*|-|body|
|マイムタイプ|mimeType|NSString*|◯|検出対象画像のMimeType|
|ファイルのbinary|data|multipart|-|検出対象画像をマルチパートで指定する|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|


### レスポンス
<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>

  <tr>
  
    <td>人体検出結果</td>
    <td colspan="2" text-align="center">bodyDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する。</td>
  </tr>
  <tr>

    <td>人体検出領域中心座標(x)</td>
    <td rowspan="5"></td>
    <td >x</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心X座標。<br>0.0~1.0</td>
  </tr>
  <tr>
  
    <td>人体検出領域中心座標(y)</td>
    <td>y</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心Y座標。<br>0.0~1.0</td>
  </tr>
  <tr>
  

    <td>人体検出領域幅(w)</td>
    <td >width</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅。<br>※領域幅が提供できない場合は 出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
  
    <td>人体検出領域幅(h)</td>
    <td >height</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
  
    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>解析の信頼度。<br>0.0~1.0</td>
  </tr>
</table>


## <a name="hand_detect_post">Hand Detect POST API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Hand Detect API Post|2.0.0|同期I/F|

### 概要
画像をマルチパートでリクエスト送信しデバイスと通信を行い手検出処理を行って検出結果を返す。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/humandetect/detection/hand|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|インターフェース名|interface|NSString*|-|detection|
|取得対象属性|attribute|NSString*|-|hand|
|マイムタイプ|mimeType|NSString*|◯|検出対象画像のMimeType|
|ファイルのbinary|data|multipart|-|検出対象画像をマルチパートで指定する|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>

  <tr>

    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>

  <tr>

    <td>手検出結果</td>
    <td colspan="2" text-align="center">handDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する。</td>
  </tr>
  <tr>

    <td>手検出領域中心座標(x)</td>
    <td rowspan="5"></td>
    <td >x</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心X座標。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域中心座標(y)</td>
    <td>y</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心Y座標。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域幅(w)</td>
    <td >width</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅。<br>※領域幅が提供できない場合は 出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域幅(h)</td>
    <td >height</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>解析の信頼度。<br>0.0~1.0</td>
  </tr>
</table>

## <a name="face_detect_post">Face Detect POST API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Hand Detect API Post|2.0.0|同期I/F|

### 概要
画像をマルチパートでリクエスト送信しデバイスと通信を行い顔検出処理を行って検出結果を返す。

### リクエスト
|HTTPメソッド|URI|
|:--|:--|
|POST|/gotapi/humandetect/detection/face|

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-|DConnectMessageAction|-| DConnectMessageActionPost|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|インターフェース名|interface|NSString*|-|detection|
|取得対象属性|attribute|NSString*|-|face|
|マイムタイプ|mimeType|NSString*|◯|検出対象画像のMimeType|
|ファイルのbinary|data|multipart|-|検出対象画像をマルチパートで指定する|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|
|目の座標検出しきい値|eyeThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|鼻の座標検出しきい値|noseThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|口の座標検出しきい値|mouthThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|目つむり検出しきい値|blinkThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|年齢推定しきい値|ageThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|性別推定しきい値|genderThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|顔向き推定しきい値|faceDirectionThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|視線推定しきい値|gazeThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|表情推定しきい値|expressionThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|


### レスポンス
|Content-Type|形式|HTTPステータス|
|:--|:--|:--|
|application/json|JSON|200|

<table>
  <tr>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
     <tr>

    <td>処理結果</td>
    <td colspan="3" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>

  <tr>

    <td>顔検出結果</td>
    <td colspan="3" text-align="center">faceDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する</td>
  </tr>
  <tr>

    <td >目の座標推定結果</td>
    <td rowspan="50"></td>
    <td colspan="2">eyePoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出た
ときに出現する</td>
  </tr>
  <tr>

    <td>左目の中心座標(x)</td>
    <td rowspan="9"></td>
    <td >leftEyeX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>左目の中心座標(y)</td>
    <td >leftEyeY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>左目の領域幅(w)</td>
    <td >leftEyeWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>左目の領域幅(h)</td>
    <td >leftEyeHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>右目の中心座標(x)</td>
    <td >rightEyeX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>右目の中心座標(y)</td>
    <td >rightEyeY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>右目の領域幅(w)</td>
    <td >rightEyeWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>右目の領域幅(h)</td>
    <td >rightEyeHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>

    <td >鼻の座標推定結果</td>
    <td colspan="2">nosePoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>鼻の中心座標(x)</td>
    <td rowspan="5"></td>
    <td >noseX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>鼻の中心座標(y)</td>
    <td >noseY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>鼻の領域幅(w)</td>
    <td >noseWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
  
    <td>鼻の領域幅(h)</td>
    <td >noseHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>

    <td >口の座標推定結果</td>
    <td colspan="2">mouthPoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>口の座標(x)</td>
    <td rowspan="5"></td>
    <td >mouthX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>口の座標(y)</td>
    <td >mouthY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

   <td>口の領域幅(w)</td>
    <td >mouthWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>

  <tr>
  
    <td>口の領域幅(h)</td>
    <td >mouthHeight</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
  
    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td >口の座標推定結果</td>
    <td colspan="2">mouthPoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>口の座標(x)</td>
    <td rowspan="5"></td>
    <td >mouthX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>口の座標(y)</td>
    <td >mouthY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>口の領域幅(w)</td>
    <td >mouthWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
    <tr>

    <td>口の領域幅(h)</td>
    <td >mouthHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td >目つむり推定結果</td>
    <td colspan="2">blinkResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>目つむり度合(左)</td>
    <td rowspan="3"></td>
    <td >leftEye</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>目つむり度合(右)</td>
    <td >rightEye</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>


    <td >年齢推定結果</td>
    <td colspan="2">ageResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>年齢</td>
    <td rowspan="2"></td>
    <td >age</td>
    <td>double</td>
    <td>○</td>
    <td>年齢</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>
  

    <td>性別推定結果</td>
    <td colspan="2">genderResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>性別</td>
    <td rowspan="2"></td>
    <td >gender</td>
    <td>NSString*</td>
    <td>○</td>
    <td>“male”:男性<br>“female”:女性</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>
  

    <td>顔向き推定結果</td>
    <td colspan="2">faceDirectionResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>左右方向角度</td>
    <td rowspan="4"></td>
    <td >yaw</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>
  <tr>


    <td>上下方向角度</td>
    <td >pitch</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>
  <tr>


    <td>顔傾き角度</td>
    <td >roll</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>

  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td >視線推定結果</td>
    <td colspan="2">gazeResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>左右角度</td>
    <td rowspan="3"></td>
    <td >gazeLR</td>
    <td>double</td>
    <td>○</td>
    <td>-90~90[degree]</td>
  </tr>
  <tr>


    <td>上下角度</td>
    <td >gateUD</td>
    <td>double</td>
    <td>○</td>
    <td>-90~90[degree]</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td >表情推定</td>
    <td colspan="2">expressionResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>スコアの表情</td>
    <td rowspan="2"></td>
    <td >expression</td>
    <td>double</td>
    <td>○</td>
    <td>"unknown":無表情<br>"smile":笑 い/喜び<br>"surprise":驚 き<br>"mad":怒り<br>"sad":悲しみ</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>


</table>




## <a name="body_detect_event">Body Detect EVENT API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Body Detect EVENT API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスが人体検出したときにイベントを返す。
イベントを登録する時に、閾値などの値をリクエストパラメータと共に設定することができる。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-| DConnectMessageAction|-| DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|セッションキー|sessionKey|NSString*|-|イベントセッションID|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|取得対象属性|attribute|NSString*|-|onbodydetection|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|


### メッセージ

<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>

  <tr>

    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>

    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>humandetect</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onbodydetection</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>人体検出結果</td>
    <td colspan="2" text-align="center">bodyDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する。</td>
  </tr>
  <tr>
    <td>人体検出領域中心座標(x)</td>
    <td rowspan="5"></td>
    <td >x</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心X座標。<br>0.0~1.0</td>
  </tr>
  <tr>
    <td>人体検出領域中心座標(y)</td>
    <td>y</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心Y座標。<br>0.0~1.0</td>
  </tr>
  <tr>
    <td>人体検出領域幅(w)</td>
    <td >width</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅。<br>※領域幅が提供できない場合は 出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
    <td>人体検出領域幅(h)</td>
    <td >height</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>解析の信頼度。<br>0.0~1.0</td>
  </tr>
</table>




## <a name="hand_detect_event">Hand Detect EVENT API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Hand Detect EVENT API|2.0.0|同期I/F|

### 概要
デバイスが手検出したときにイベントを返す。
イベントを登録する時に、閾値などの値をリクエストパラメータと共に設定することができる。

### リクエスト

|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-| DConnectMessageAction|-| DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|セッションキー|sessionKey|NSString*|-|イベントセッションID|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|取得対象属性|attribute|NSString*|-|onhanddetection|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|


### メッセージ
|イベント名|Content-Type|
|:--|:--|
|onhanddetection|application/json|

<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>

    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>humandetect</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onhanddetection</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>

    <td>手検出結果</td>
    <td colspan="3" text-align="center">handDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する。</td>
  </tr>
  <tr>

    <td>手検出領域中心座標(x)</td>
    <td rowspan="5"></td>
    <td colspan="2">x</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心X座標。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域中心座標(y)</td>
    <td colspan="2">y</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域の中心Y座標。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域幅(w)</td>
    <td colspan="2">width</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅。<br>※領域幅が提供できない場合は 出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>手検出領域幅(h)</td>
    <td colspan="2">height</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>

    <td>信頼度</td>
    <td colspan="2">confidence</td>
    <td>double</td>
    <td>-</td>
    <td>解析の信頼度。<br>0.0~1.0</td>
  </tr>
</table>


## <a name="face_detect_event">Face Detect EVENT API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Hand Detect EVENT API|2.0.0|同期I/F|

### 概要
デバイスが顔検出したときにイベントを返す。
イベントを登録する時に、閾値などの値をリクエストパラメータと共に設定することができる。

### リクエスト
|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|
|操作内容|-| DConnectMessageAction|-| DConnectMessageActionPut|
|サービスID|serviceId|NSString*|-|取得対象スマートデバイス|
|セッションキー|sessionKey|NSString*|-|イベントセッションID|
|API名|api|NSString*|-|gotapi|
|プロファイル名|profile|NSString*|-|humandetect|
|取得対象属性|attribute|NSString*|-|onbodydetection|
|検出しきい値|threshold|double|◯|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(w)|minWidth|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|検出最小サイズ(h)|minHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(w)|maxWidth|double|◯|minWidth < maxWidthとすること、省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|検出最大サイズ(h)|maxHeight|double|◯|minHeight < maxHeightとすること、省略時はデバイス初期値。<br>設定できる値の範囲:0.0~1.0|
|利用するオプション機能|options|NSArray*|-|利用するオプション機能を指定する。複数指定可能。省略時は指定なし。<br>※使用できるオプションは無し。|
|目の座標検出しきい値|eyeThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|鼻の座標検出しきい値|noseThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|口の座標検出しきい値|mouthThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|目つむり検出しきい値|blinkThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|年齢推定しきい値|ageThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|性別推定しきい値|genderThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|顔向き推定しきい値|faceDirectionThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|視線推定しきい値|gazeThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|
|表情推定しきい値|expressionThreshold|double|-|省略時はデバイス初期値<br>設定できる値の範囲:0.0~1.0|


### メッセージ
|イベント名|Content-Type|
|:--|:--|
|onfacedetection|application/json|

<table>
  <tr>

    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>

    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>NSString*</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>

    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>NSString*</td>
    <td>-</td>
    <td>humandetect</td>
  </tr>
  <tr>

    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>NSString*</td>
    <td>-</td>
    <td>onfacedetection</td>
  </tr>
  <tr>

    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>NSString*</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>

    <td>顔検出結果</td>
    <td colspan="3" text-align="center">faceDetects</td>
    <td>DConnectArray*</td>
    <td>-</td>
    <td>検出された数分出現する</td>
  </tr>
  <tr>

    <td >目の座標推定結果</td>
    <td rowspan="50"></td>
    <td colspan="2">eyePoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出た
ときに出現する</td>
  </tr>
  <tr>

    <td>左目の中心座標(x)</td>
    <td rowspan="9"></td>
    <td >leftEyeX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>左目の中心座標(y)</td>
    <td >leftEyeY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>左目の領域幅(w)</td>
    <td >leftEyeWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>左目の領域幅(h)</td>
    <td >leftEyeHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>右目の中心座標(x)</td>
    <td >rightEyeX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>右目の中心座標(y)</td>
    <td >rightEyeY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>右目の領域幅(w)</td>
    <td >rightEyeWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>右目の領域幅(h)</td>
    <td >rightEyeHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>


    <td >鼻の座標推定結果</td>
    <td colspan="2">nosePoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>鼻の中心座標(x)</td>
    <td rowspan="5"></td>
    <td >noseX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>鼻の中心座標(y)</td>
    <td >noseY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>鼻の領域幅(w)</td>
    <td >noseWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>鼻の領域幅(h)</td>
    <td >noseHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>


    <td >口の座標推定結果</td>
    <td colspan="2">mouthPoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>口の座標(x)</td>
    <td rowspan="5"></td>
    <td >mouthX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>口の座標(y)</td>
    <td >mouthY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

   <td>口の領域幅(w)</td>
    <td >mouthWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>

  <tr>

    <td>口の領域幅(h)</td>
    <td >mouthHeight</td>
    <td>double</td>
    <td>-</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>
 
   <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td >口の座標推定結果</td>
    <td colspan="2">mouthPoints</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>口の座標(x)</td>
    <td rowspan="5"></td>
    <td >mouthX</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>口の座標(y)</td>
    <td >mouthY</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>口の領域幅(w)</td>
    <td >mouthWidth</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のX方向の幅<br>※領域幅が提供できない場合は出現しない<br>0.0~1.0</td>
  </tr>
    <tr>


    <td>口の領域幅(h)</td>
    <td >mouthHeight</td>
    <td>double</td>
    <td>○</td>
    <td>検出領域のY方向の幅<br>※領域幅が提供できない場合は出現しない。<br>0.0~1.0</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>



  <tr>


    <td >目つむり推定結果</td>
    <td colspan="2">blinkResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>目つむり度合(左)</td>
    <td rowspan="3"></td>
    <td >leftEye</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>目つむり度合(右)</td>
    <td >rightEye</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>

  <tr>


    <td >年齢推定結果</td>
    <td colspan="2">ageResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>年齢</td>
    <td rowspan="2"></td>
    <td >age</td>
    <td>double</td>
    <td>○</td>
    <td>年齢</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>

    <td>性別推定結果</td>
    <td colspan="2">genderResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>

    <td>性別</td>
    <td rowspan="2"></td>
    <td >gender</td>
    <td>NSString*</td>
    <td>○</td>
    <td>“male”:男性<br>“female”:女性</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>
  

    <td>顔向き推定結果</td>
    <td colspan="2">faceDirectionResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>左右方向角度</td>
    <td rowspan="4"></td>
    <td >yaw</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>
  <tr>


    <td>上下方向角度</td>
    <td >pitch</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>
  <tr>


    <td>顔傾き角度</td>
    <td >roll</td>
    <td>double</td>
    <td>○</td>
    <td>-180~180[degree]</td>
  </tr>

  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>-</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td >視線推定結果</td>
    <td colspan="2">gazeResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>左右角度</td>
    <td rowspan="3"></td>
    <td >gazeLR</td>
    <td>double</td>
    <td>○</td>
    <td>-90~90[degree]</td>
  </tr>
  <tr>


    <td>上下角度</td>
    <td >gateUD</td>
    <td>double</td>
    <td>○</td>
    <td>-90~90[degree]</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>
  <tr>


    <td >表情推定</td>
    <td colspan="2">expressionResults</td>
    <td>object</td>
    <td>○</td>
    <td>結果を受信し、しきい値以上のスコアが出たときに出現する。</td>
  </tr>
  <tr>


    <td>スコアの表情</td>
    <td rowspan="2"></td>
    <td >expression</td>
    <td>double</td>
    <td>○</td>
    <td>"unknown":無表情<br>"smile":笑 い/喜び<br>"surprise":驚 き<br>"mad":怒り<br>"sad":悲しみ</td>
  </tr>
  <tr>


    <td>信頼度</td>
    <td >confidence</td>
    <td>double</td>
    <td>○</td>
    <td>0.0~1.0</td>
  </tr>


</table>

