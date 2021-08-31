Coming soon!

# 目次
- MocapForAllって何？
  - 万人のためのモーションキャプチャシステム
    - 特別な装置不要
    - ミドルクラスのPCでリアルタイム
    - 安い（9999円）
  - MocapForAllでできること
    - リアルタイムかつ正確なモーションキャプチャ
    - VMTによるSteamVR連携
    - VMCプロトコルによるアプリ連携
    - UE4, UE5, Unityへのデータ連携
    - BVH形式での書き出し

- MocapForAllのインストール方法
  - ダウンロード方法
    - 無料試用版
    - 有料版
  - インストール方法
    - 手動でのインストール
      - 本体
      - 付録
        - TemsorRTのインストール
    - ネットーワークインストーラでのインストール
  - アップデート方法
    - 手動でのアップデート
    - ネットーワークインストーラでのアップデート

- 使い方１：モーションキャプチャするための準備編
  - カメラの用意
    - どんなカメラがいいの？
      - ウェブカメラ or スマホ
      - 視野角、フレームレート、画像サイズ
    - どんなカメラ配置がいいの？
      - 垂直方向：胸～目線の高さ
      - 水平方向：正面左右45° + α
      - カメラ台数と精度、負荷
  - カメラ校正
    - カメラ校正とは？
      - 内部パラメータ：カメラ自体の情報
      - 外部パラメータ：カメラの位置情報
    - ARマーカの準備
      - 印刷はできるだけ大きく
      - 印刷されたサイズを測る
    - カメラの接続
      - カメラ制御ライブラリによる挙動の違い
    - 内部パラメータのカメラ校正手順
    - 外部パラメータのカメラ校正手順
      - 各方法の違いとおすすめの運用
      - 方法１：ChArUcoボードを使う方法（標準）
      - 方法２：ArUcoクラスターを使う方法
      - 方法３：Diamondクラスターを使う方法
      - 方法４：体の動きを使う方法
    - カメラ校正結果の保存と読み込み
  - アプリ上での調整
    - 視点の移動
    - スケールの調整
      - 下半身のスケールの効果
      - 上半身のスケールの効果
    - 動きの加工の調整
      - 足の強制接地のオンオフ
      - スムージングの調整
    - 負荷対策
      - 考慮すべき前提条件：インプットとアウトプットのフレームレート
      - CPUよりGPU
      - 速度優先モード
      - 描画対象を減らす
      - 内部解像度を下げる

- 使い方２：キャプチャしたモーションの利用編
  - VMTによるSteamVR連携
    - Virtual Motion Trackerのインストール、設定
    - MocapForAllのVMT送信設定
    - SteamVRとMocapForAllの座標合わせ
      - HMDへの追随設定をオフにする場合
    - Oculus Quest 2利用時の注意点
  - VMCプロトコルによるアプリ連携
    - モーションデータの送信
      - VRMモデル読み込み
      - 動作確認済みアプリ
    - 表情モーフデータの受信・送信
  - BVH形式での書き出し
    - ボーン構造はVRoid準拠
    - スケールはメートル法
  - UE4, UE5, Unityへのデータ連携具体例
    - VMTプロトコルでの直接連携プラグイン
    - VMC4UE、EVMC4Uによる連携

- 使い方３：その他の設定編
  - 手と顔のキャプチャ
    - キャプチャ時のトリミングのサイズ
    - 顔のモーフターゲット名の設定
  - キャラクターの追随
  - 言語
  - 設定のリセット

- FAQ
  - カメラが認識されません
  - 同機種のカメラ複数が認識されません
  - 仮想カメラが認識されません
  - モノクロのカメラは使えますか
  - ARマーカが認識されません
  - 外部パラメータのカメラ校正がうまくいきません
  - カメラ校正をしてもモーションキャプチャができません
  - 複数人のキャプチャに対応していますか？
  - VMTが動きません
  - VMTの動きがおかしいです
  - Serial numberの入力欄がありません

- 既知のバグ
  - TensorRT not working on RTX30xx series


# MocapForAllって何？
# 仕掛中～  
## 万人のためのモーションキャプチャシステム
### 特別な装置不要
ソフトウェアがインストールされたPCと、2台以上のウェブカメラがあれば、モーションキャプチャを利用することが出来ます。ウェブカメラはウェブ会議で使用するような一般的なものを使用できます。またスマートフォン、タブレットなどをアプリケーションを用いて、Wi-Fi接続の上ウェブカメラ化することで利用ことも出来ます。
### ミドルクラスのPCでリアルタイム
必要なPCスペックは、ミドルクラスで十分動作可能です。例えばSurface Pro 7 で 17fps前後、GTX1080Ti なら 30～60fpsで動作します。
### 安い（9999円）
予算が限られている環境でも、全身のモーションキャプチャが可能になります。インディーズ（アマチュア）での製作活動、教育目的や社内での利用などに選択肢として加えることが出来ます。	
## MocapForAllでできること
### リアルタイムかつ正確なモーションキャプチャ
キャプチャ結果を公開仕様で、ネットワーク上にリアルタイムで出力することが出来ます。また身体にマーカーの装着は必要ないにもかかわらず、従来の光学式に近い正確なモーションキャプチャが可能です。
### VMTによるSteamVR連携
Virtual Motion Trackerを介すことで、SteamVRでVRゲームを遊んだり、VRソフトウェアを製作したりすることが出来ます。
### VMCプロトコルによるアプリ連携
VMCプロトコルを介して、様々なアプリケーションと連携しその機能を利用することが出来ます。
### UE4, UE5, Unityへのデータ連携
OSC（VMCプロトコルやVMTプロトコル等）　UE4, UE5, Unityのゲームエンジンへキャプチャ結果のデータを送信し、ゲーム開発に利用することが出来ます。
### BVH形式での書き出し
BVH形式ファイルでのキャプチャ結果データのエクスポートが可能です。
# MocapForAllのインストール方法
## ダウンロード方法
### 無料試用版
無料体験版を用意しており、下記URLよりダウンロード可能です。  
こちらで有料版購入前に、有用性をご確認いただけます。また有料版の購入には、無料体験版の試用が条件となります。購入をご検討の方は、まずはこちらをダウンロードください。  
無料体験版配布には、BOOTHを利用しております。BOOTHの利用には、pixivのアカウントが必要となります。予めご了承ください。  
https://akiya-souken.booth.pm/items/3026474
### 有料版
購入前に、無料体験版でソフトウェアがお客様の環境で問題なく動作することを必ずご確認ください。  
購入前に下記URLへお進みいただき、利用規約を必ずご確認ください。  
同意いただける場合は、購入用パスワードが入手でき、BOOTHの購入ページへお進みいただけます。  
https://vrlab.akiya-souken.co.jp/product#buy
## インストール方法
### 手動でのインストール
#### 本体
1.「MocapForAll_Full_v1.8.zip」をダウンロードして展開（解凍）します。  
2.（省略可）Appendixに付属の機能が不要な場合はこの手順はスキップしてください。  
「AppendixN_xxxxx_yyyyy.zip」をダウンロードして展開します。  
「MocapForAll_Full_v1.9.1\MocapForAll」を「AppendixN_xxxxx_yyyyy\MocapForAll」で上書きします。  
3.「MocapForAll_Full_v1.9.1」フォルダでMocapForAll.exeを実行します。  
4.「UE4 Prerequisites」のインストール画面が表示された場合は、インストールしてください。  
#### 付録
##### TensorRTのインストール
このセクションは、1ms/フレームでもパフォーマンスを向上させたい熟練した方のみを対象としています。  
（例えば開発環境のGTX1080Tiだと、TensorRTはDirectMLに比べてPrecisionモードで 約1ms/フレーム/カメラ だけ優れた性能を発揮します）  
CUDA、cuDNN、TensorRTをサポートするNvidia製のGPUが必要です。  
RTX30**シリーズはサポートされていません。  

1. 「CUDA11.0.3」を「[こちら（外部リンク）](https://developer.nvidia.com/cuda-11.0-update1-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork)」からインストールします。  
インストーラーがNVIDIAドライバーのインストールに失敗する場合があることに注意してください。その場合は、最新のNVIDIAドライバーを手動でインストールしてください。  
  ![CUDA](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/blob/main/images/CUDA.png)  
2. 「cuDNN v8.0.2 (July 24th, 2020), for CUDA 11.0」を「[こちら（外部リンク）](https://developer.nvidia.com/rdp/cudnn-archive)」からダウンロードして展開（解凍）します。　 
  ![cuDNN](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/blob/main/images/cuDNN.png)  
3. 展開されてできた、  
* cudnn-11.0-windows-x64-v8.0.2.39\cuda\bin
* cudnn-11.0-windows-x64-v8.0.2.39\cuda\include
* cudnn-11.0-windows-x64-v8.0.2.39\cuda\lib  
の3つのフォルダをコピーもしくはカットして、「C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0」へペーストし下記同名フォルダを上書きします。  
* C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\bin
* C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\include
* C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\lib  
4. システム環境変数に、変数名「CUDNN_PATH」を新規で追加し、その際に変数値を「C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0」に設定します。  
※システム環境変数は、「スタートメニュー→設定→システム→詳細情報→関連設定：システムの詳細設定→環境変数」で、新規追加が可能です。  
5. 「TensorRT7.1.3.4」を「[こちら（外部リンク）](https://developer.nvidia.com/nvidia-tensorrt-7x-download)」からダウンロードして展開（解凍）します。  
※NVIDIAアカウントが必要となります。お持ちでない方は、新規作成をお願いします。  
  ![TensorRT](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/blob/main/images/TensorRT.png)  
6. 上記Zipを展開したフォルダの中のlibフォルダを環境変数「Path」に編集で変数値を新規で追加します。  
（変数値例：「C:\Program Files\NVIDIA GPU Computing Toolkit\TensorRT-7.1.3.4\lib」）  
7. システム環境変数に、変数名「ORT_TENSORRT_ENGINE_CACHE_ENABLE」を新規で追加し、その際に変数値を「1」に設定します。  
8. システム環境変数に、変数名「ORT_TENSORRT_CACHE_PATH」を新規で追加し、その際に変数値をキャッシュファイルを保存する任意のパス（「C:\temp」など）に設定します。  
（TensorRTのその他のオプションについては、「[こちら（外部リンク）](https://www.onnxruntime.ai/docs/reference/execution-providers/TensorRT-ExecutionProvider.html#configuration-options)」を参照してください） 　
（環境変数は「EnvironmentVariables.png」や「EnvironmentVariables2.png」のようになります。）  
（環境変数「Path」は「Path.png」のようになります。）  
MocapForAll内の設定で、DNNの実行環境を「GPU_TensorRT」  
### ネットーワークインストーラでのインストール
1.「Network_Installer_-_MocapForAll_Full_v1.9.1.zip」をダウンロードして展開（解凍）します。  
2.「Network_Installer_-_MocapForAll_Full_v1.9.1.exe」を実行します。  
3. スタートメニューからMocapForAllを実行するか、インストールパスでMocapForAll.exeを実行します。  
4.「UE4 Prerequisites」のインストール画面が表示された場合は、インストールしてください。  
# ～仕掛中  
## アップデート方法
### 手動でのアップデート
### ネットーワークインストーラでのアップデート

# 使い方１：モーションキャプチャするための準備編
## カメラの用意
PCに接続可能なWebカメラ等を最低2台ご用意ください。 

### どんなカメラがいいの？
MocapForAllがインストールされたPCに接続可能なWEBカメラやスマートフォンをご用意ください。接続方法は有線・無線を問いません。  
スマートフォンを使用する場合は[DroidCam](https://www.dev47apps.com/)や[Iriun](https://iriun.com/)など、スマートフォンをPCのWebカメラとして利用できるアプリをご利用ください。  

#### ウェブカメラ or スマホ
ウェブカメラとスマートフォンどちらがより精度が高い等のデータはございませんので、お手元にある機材を実際に接続してご確認をお願いいたします。  
またスマートフォンなどのバッテリー駆動の機材を使用する際は、バッテリー切れにご注意ください。

#### 視野角、フレームレート、画像サイズ
それぞれ推奨値は設けておりませんが、参考までに以下をご確認ください。  
* **視野角**は広い方がアクティングエリアを広く確保できます。しかし魚眼レンズを使用される場合は画像の歪み等により正しくキャプチャーできない可能性がございますので推奨いたしません。  
* **フレームレート**が低い場合、その値がキャプチャ結果のフレームレートのボトルネックとなり得ます。ご自身が必要とされるキャプチャ結果のフレームレートの値以上のカメラをご用意いただくことを推奨いたします。  
* **画像サイズ**は高いほど精度の向上が予想されますが、定量的なデータはございません。我々は通常HD程度の画像サイズのカメラを使用してテストを行っております。

### どんなカメラ配置がいいの？
最低2台のカメラに同時に全身が映る位置への設置をお願いいたします。  

#### 垂直方向：胸～目線の高さ
カメラを設置する高さはキャプチャ対象の胸～目線の高さを推奨しています。  
極端に見上げる・見下げる設置となる場合キャプチャの精度が下がる可能性がございます。   

#### 水平方向：正面左右45° + α
カメラの水平方向の位置はキャプチャ対象正面からそれぞれ45°程度の角度をつけて設置することを推奨しています。  
キャプチャ対象と2つのカメラが一直線上に位置してしまうと奥行方向の情報が取得できないため、精度が下がる可能性がございます。  
参考として我々が設置しているカメラの位置をご紹介します。  
  ![カメラの設置位置](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/blob/main/images/camera_placing.png?raw=true)  

#### カメラ台数と精度、負荷
カメラの台数を増やすことでキャプチャ対象の死角が減るため、精度の向上が期待されます。しかしこれについての定量的なデータはございません。  
一方でカメラ台数を増やすことでPCへの負荷も上昇しますので、お使いのPCのスペックによってはキャプチャ結果のフレームレートの低下等の可能性がございます。  
[椅子に座る人のキャプチャ-カメラ2台でのキャプチャ結果](https://twitter.com/i/status/1397023364623998977)  
[椅子に座る人のキャプチャ-カメラ4台でのキャプチャ結果](https://twitter.com/i/status/1397121208257110019)  

## カメラ校正
### カメラ校正とは？
カメラ校正は、カメラ画像中での位置と現実世界での位置を対応付けるための情報を取得する作業です。この節では、カメラ校正で何をやっているのかの概念といくつかの注意点を説明します。

MocapForAllでは、下記の二つの情報を取得します。

- 内部パラメータ（カメラ自体の特徴）
- 外部パラメータ（カメラの実世界での位置）

#### 内部パラメータとは
カメラのレンズの焦点距離 *f* および光軸の中心 *Cx, Cy* といった、**カメラそれ自体の特徴**を表す情報です。  
これはカメラ（とレンズ)に固有のもので、基本的に変化しません。そのため、**一度正しく取得すればそれ以降は再取得は不要**になります。  
数学的には、「カメラ画像中の座標」と「カメラ座標系での座標」の関係を記述する行列で表されます。アプリ画面上に表示されているのはこの値です。  
![Camera-Calibration-Intrinsic-Equation](Camera-Calibration-Intrinsic-Equation.png)  

![Camera-Calibration-Intrinsic-Geometry](Camera-Calibration-Intrinsic-Geometry.png)  

##### オートフォーカスについての注意
オートフォーカスが入っているカメラは、フォーカスが変化すると焦点距離が変わってしまうため、内部パラメータも変わってしまうことに注意してください。  
経験的には、一般的な携帯電話のレベルのオートフォーカスではいちいち再取得しなくても問題になることはほとんどないですが、もし高い精度が出ない場合はカメラのオートフォーカスを疑う必要があるかもしれません。  

#### 外部パラメータとは
カメラが現実世界のどこにあって *T* どういう向きを向いているか *R* という、**カメラの実世界での位置**を表す情報です。  
原理的には、カメラを部屋の中で完全に固定してしまえば変化しないものとして扱うことができますが、カメラを固定したつもりでも**時間の経過とともに少しずつずれてしまったりするので、基本的には使用開始時に毎回再取得**することをお勧めします。  
数学的には、「カメラ座標系での座標」と「世界座標系での座標」の関係を記述する行列で表されます。アプリ画面上に表示されているのはこの値です。

![Camera-Calibration-Extrinsic-Equation](Camera-Calibration-Extrinsic-Equation.png)  

![Camera-Calibration-Extrinsic-Geometry](Camera-Calibration-Extrinsic-Geometry.png)  

##### 外部パラメータの取得の4つの方式
MocapForAllでは、外部パラメータの取得には下記の4つのやり方があります。それぞれ、準備と実施方法が異なるので注意してください。

|  やり方  |  精度  |  手軽さ  |  使える空間の大きさ  | 　評価  |
| ---- | ---- | ---- | ---- | ---- |
|  1. ChArUcoボードを使うやり方 |  ◎  |  △  |  △  | 一番精度が出ますが、準備にちょっとした工作が必要になる方式です。**長期的にはこのやり方が一番楽だと思います。** |
|  2. ArUcoクラスターを使うやり方   |  ○  |  ○  |  ○  | 精度と準備の手軽さを兼ね備えた方式です。**はじめての人は、まずはこのやり方で試してみることをお勧めします。** |
|  3. Diamondクラスターを使うやり方 |  ◎  |  ×  |  ◎  | 準備が大変ですが、複数のマーカの相対位置を別途測定することにより、多数のカメラで広範囲をキャプチャをしたい場合などに使えるやり方です。 |
|  4. 人の動きを使うやり方    |  △  |  ◎  |  ○  | マーカを印刷できない、あるいは、マーカの設置に適さない環境（例えば野外）でキャプチャをする場合に使えるやり方です。 |



### カメラ校正の準備1：ARマーカの印刷
カメラ校正を行うためには、「位置がわかっている現実世界の座標がカメラ画像上でどこにあるか」を知る必要があります。そこで、下記に述べる「特定の画像」を実際に使うカメラで撮影してもらい、その撮影結果から上述のカメラの情報をアプリ側で算出する、ということを行います。  
この節では、カメラ校正の準備として、これらの画像を印刷していきます。

#### 内部パラメータの取得で使う画像の印刷
[この画像](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/resources/calibration/IntrinsicCalibration.png)を使います。  
まだカメラを固定していない場合は、印刷は不要です。この画像をPCのディスプレイに表示して使います。  
すでにカメラを固定済みの場合は、これをA4程度の大きさで印刷してください。大きさは厳密である必要はありません。ダンボールなどに貼り付けて平面の状態を保てるようにしておいてください。  
![Camera-Calibration-Intrinsic-Marker](Camera-Calibration-Intrinsic-Marker.jpg)  

#### 外部パラメータの取得で使う画像の印刷
先に説明した[外部パラメータの取得の4つの方式](#外部パラメータの取得の4つの方式)により、使用する画像が異なります。

1. ChArUcoボードを使うやり方  
[この画像](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/resources/calibration/ExtrinsicCalibration.png)を使います。これを**できればA2以上**のサイズで印刷してください。  
「A2で印刷できるプリンタがない！」という場合（私もです）、画像を二つにわけてA3用紙2枚に印刷し、テープでくっつけるのがおすすめです。  
![Camera-Calibration-Extrinsic-Marker-Charuco](Camera-Calibration-Extrinsic-Marker-Charuco.jpg)  
このようにダンボールなどに貼り付け、きれいな平面の状態を保てるようにしておくと、後々まで使い続けることができます。  
（上の写真のものは3か月ほど使い込んでいますが、現役です)
2. ArUcoクラスターを使うやり方  
    [このzip](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/resources/calibration/ArucoMarkers.zip)にある"ArucoMarker0.png"と"同1"、"同2"を使います。これをA4かA3サイズで印刷してください。それほど広くない部屋ならA4で十分です。  
    ![Camera-Calibration-Extrinsic-Marker-Aruco](C:\Users\AkiyaSouken\Documents\GitHub\MocapForAll-Wiki.wiki\Camera-Calibration-Extrinsic-Marker-Aruco.jpg)  
3. Diamondクラスターを使うやり方  
    [このzip](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/resources/calibration/DiamondMarkers.zip)にある"diamondMarker0.png"およびそれ以降を使います。「1.ChArUcoボードを使うやり方」と同様に、A2以上のサイズで印刷してください。 ![Camera-Calibration-Extrinsic-Marker-Diamond](Camera-Calibration-Extrinsic-Marker-Diamond.jpg)
4. 人の動きを使うやり方  
    特に準備するものはありません。



### カメラ校正の準備2：マーカのサイズの計測
外部パラメータの取得で使う画像については、実際に印刷されたマーカのサイズを測る必要があります。これがキャプチャされたモーションのスケールの基準になります。  
先に説明した[外部パラメータの取得の4つの方式](#外部パラメータの取得の4つの方式)により、下記の通り計測する箇所が異なります。  

1. ChArUcoボードを使うやり方  
![Which_side_to_measure_-_ChArUco_board](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_ChArUco_board_(default).png)   
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > ChArUco board [m]」に入力します。単位はメートルです。  
![Which_side_to_measure_-_ChArUco_board](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Settings-Calibration.png)   

2. ArUcoクラスターを使うやり方  
![Which_side_to_measure_-_ArUco_marker](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_ArUco_marker.png)  
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > ArUco marker [m]」に入力します。単位はメートルです。

3. Diamondクラスターを使うやり方  
![Which_side_to_measure_-_Diamond_marker](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_Diamond_marker.png)  
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > Diamond marker [m]」に入力します。単位はメートルです。

4. 人の動きを使うやり方  
自身の身長を測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > Human hight [m]」に入力します。単位はメートルです。


### カメラの接続
少なくとも2台のカメラをPCに接続します。  
MocapForAllのウィンドウ上部の「Add camera」ボタンを使用するカメラの数だけクリックします。  
「Camera:」の横のプルダウンボックスを選択し、接続したカメラを探します。 
 ![Camera-Add](Camera-Add.gif)

「Image size」横のボックスにサイズを入力し「Apply」をクリックすると、カメラの画像サイズを変更できます。（カメラが指定された画像サイズをサポートしている必要があります。）
カメラの画像サイズの変更に失敗することがありますが、その場合はカメラを閉じてから少し待って、再度お試しください。

画像の左右反転ができます。一部のカメラはデフォルトで画像が鏡像になっていることに注意してください。画像が鏡像になっているとARマーカが読み込めません。

画像の回転ができます。キャプチャ開始時点は人が真っすぐ立っている画像でなければ認識できないので、カメラの設置状況に合わせて画像を回転してください。


#### カメラ制御フレームワークの選択
MocapForAllのウィンドウ上部の「Add camera」の横の「▼」を押すと、カメラの制御に使うフレームワークを選択できます。 

 ![Camera-Add-Framework](Camera-Add-Framework.png)

- **Direct show:** Microsoftのメディアフレームワーク。OBS-VirtualCamプラグインが使えます。
- **UE4 media player:** UE4のメディアフレームワーク。高解像度での性能に優れています。一部のカメラは動作しないようです。

UE4 media playerで動作するカメラならば、そちらがおすすめです。動作しない場合はDirect Showを使いましょう。


### 内部パラメータのカメラ校正手順
[内部パラメータの取得で使う画像の印刷](#内部パラメータの取得で使う画像の印刷)で画像を印刷していない場合は、[この画像](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/resources/calibration/IntrinsicCalibration.png)を任意のアプリで画面にできるだけ大きく表示します。

MocapForAllで「Camera > Calibration > Intrinsic」の下の「Start」ボタンをクリックします。  
10秒間程度、さまざまな角度からカメラで画像を写してください。カメラを固定済みの場合は、カメラでなく画像の方を動かします。  
カメラ校正が完了すると、アプリの画面上に内部パラメータが表示され、「☑Calibrated」となります。

![Camera-Calibration-Intrinsic-Execution](Camera-Calibration-Intrinsic-Execution.gif)　

完了したら「Save」からカメラ校正結果を保存しておきます。


### 外部パラメータのカメラ校正手順
#### 方法１：ChArUcoボードを使う方法（標準）
[外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を床に置きます。これがモーションキャプチャの原点になります。  
床に置いた画像が見える場所にカメラを設置します。  

MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**ChArUco board (default)**」を選択します。
「Camera > Calibration > Extrinsic」の下の「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「☑Calibrated」となります。

![Camera-Calibration-Extrinsic-Execution-Charuco](Camera-Calibration-Extrinsic-Execution-Charuco.gif)



#### 方法２：ArUcoクラスターを使う方法

[外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を床に置きます。「arucoMarker0.png」がモーションキャプチャの原点になります。  
床に置いた画像が見える場所にカメラを設置します。  

MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**ArUco cluster**」を選択します。
「Camera > Calibration > Extrinsic」の下の「Scan markers」ボタンをクリックします。マーカの位置関係がスキャンされ、しばらくすると3Dビューポート上にマーカが表示されます。

マーカがスキャンできたら「Stop scanning」をクリックし、次に「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「☑Calibrated」となります。  

![Camera-Calibration-Extrinsic-Execution-Aruco](Camera-Calibration-Extrinsic-Execution-Aruco.gif)



#### 方法３：Diamondクラスターを使う方法

[外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を、カメラのフレームに収まる程度の距離をおいて配置します。「diamondMarker0.png」がモーションキャプチャの原点になります。

MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**Diamond cluster**」を選択します。

カメラのうちの任意の一つの「Camera > Calibration > Extrinsic」の下の「Scan markers」ボタンをクリックします。そのカメラで、「diamondMarker0.png」を映します。次に、「diamondMarker0.png」といずれかのマーカを同時に映します。マーカの位置関係がスキャンされ、しばらくすると「diamondMarker0.png」を原点として当該のマーカの位置が確定し、当該マーカが3Dビューポート上に表示されます。

位置が確定済みのマーカと位置が未確定のマーカについて、上記の作業を繰り返し、全マーカの位置が確定したら「Stop scanning」をクリックします。

カメラを位置確定済みのマーカが見える位置に設置し、「Camera > Calibration > Extrinsic」の下の「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「☑Calibrated」となります。  

![Camera-Calibration-Extrinsic-Execution-Diamond](Camera-Calibration-Extrinsic-Execution-Diamond.gif)

#### 方法４：体の動きを使う方法

[カメラ校正の準備2：マーカのサイズの計測](#カメラ校正の準備2：マーカのサイズの計測)で正しい値を入力していれば、3Dビューポート上でカメラの位置を確認できます。  
カメラが床より下の位置に表示される場合がある可能性があることに注意してください（この場合、キャリブレーションが失敗しています）。

完了したら「Save」からカメラ校正結果を保存しておきます。

### カメラ校正結果の保存と読み込み
## アプリ上での調整
### 視点の移動
### スケールの調整
#### 下半身のスケールの効果
#### 上半身のスケールの効果
### 動きの加工の調整
#### 足の強制接地のオンオフ
#### スムージングの調整
### 負荷対策
#### 考慮すべき前提条件：インプットとアウトプットのフレームレート
#### CPUよりGPU
#### 速度優先モード
#### 描画対象を減らす
#### 内部解像度を下げる

# 使い方２：キャプチャしたモーションの利用編
## VMTによるSteamVR連携
### Virtual Motion Trackerのインストール、設定
### MocapForAllのVMT送信設定
### SteamVRとMocapForAllの座標合わせ
#### HMDへの追随設定をオフにする場合
### Oculus Quest 2利用時の注意点
## VMCプロトコルによるアプリ連携
### モーションデータの送信
#### VRMモデル読み込み
#### 動作確認済みアプリ
### 表情モーフデータの受信・送信
## BVH形式での書き出し
### ボーン構造はVRoid準拠
### スケールはメートル法
## UE4, UE5, Unityへのデータ連携具体例
### VMTプロトコルでの直接連携プラグイン
### VMC4UE、EVMC4Uによる連携

# 使い方３：その他の設定編
## 手と顔のキャプチャ
### キャプチャ時のトリミングのサイズ
### 顔のモーフターゲット名の設定
## キャラクターの追随
## 言語
## 設定のリセット

# FAQ
## カメラが認識されません
## 同機種のカメラ複数が認識されません
同機種のカメラをPCに接続する場合、アプリ内のカメラ選択のプルダウン内に一部のカメラが表示されない（検出されない）問題がございます。その場合は表示されないカメラデバイスにレジストリエディタから任意のFriendlyNameを設定すると認識される可能性がございます。  
FriendlyNameの設定・変更の方法はお使いの環境により異なりますので検索等で各自お調べください。レジストリの書換となりますのでバックアップを取るなど対策をお勧めいたします。  
## 仮想カメラが認識されません
## モノクロのカメラは使えますか
いいえ、このアプリではモノクロのカメラは使用できません。RGBカメラをご使用ください。  
## ARマーカが認識されません
## 外部パラメータのカメラ校正がうまくいきません
## カメラ校正をしてもモーションキャプチャができません
## 複数人のキャプチャに対応していますか？
いいえ、現在のところ1名のみのトラッキングが可能です。そのためカメラには原則1名のみが映るようにしてください。  
## VMTが動きません
## VMTの動きがおかしいです
## Serial numberの入力欄がありません
最新のMocapForAllを再インストールください。バージョン1.0以降からHMDのシリアルナンバー入力欄は削除されております。  

# 既知のバグ
## TensorRT not working on RTX30xx series
## 

## MocapForAllと他のツールとの違い
### VIVE tracker
### Kinect
### OpenPose
### IMU mocap suits


いるもの：
- PC
- ウェブカメラ２台（スマホ等をウェブカメラ化するアプリを使ってもOK）
- 2m x 2mくらいの空間

(I'm using Xiaomi Redmi Note 9S and Huawei MediaPad T2 8.0 Pro)

カメラ画像から人のいる領域を切り出して例えば256x256ピクセルに縮小してAIへの入力とするという処理を、DirectShowの場合はCPUで、UE4 Media Playerの場合はGPUで行っています。
この処理はふつうCPUの方が遅いため、DirectShowでは高解像度で動きがモタつきます。
AIへの入力後は共通の処理になるため、UE4 Media Player と Direct show を混在させても問題はありません。

https://discord.com/channels/846966449737433169/849531200384925736/865032161027686411

FOV is important. Some people use 120 degree FOV cameras, and it seems they work very well. (However, fisheye lenses are not recommended as distortion can affect accuracy.)
If you need hand tracking, resolution is important (In our experiments there was a noticeable difference between 640x480 and 1280x960). Otherwise, resolution is less important.
Unfortunately, I only own a 30 fps camera, so I'm not sure how important fps is. However, running MocapForAll at 60fps is so difficult, I think 30fps cameras will suffice.

魚眼レンズ×
Since we use a simple pinhole model to calculate the positions of human body, lens distortion in fisheye lenses may affect the tracking result.
So I do not recommend to use fisheye lens. Though, some people use cameras with 120 degree FOV, and it seems they works well.

One of the possible reasons is your camera image is rotated. At the beginning, the AI only can find person standing straight.
Also, check that at least 2 of your cameras can see your whole body.

it does not work below 4 fps

You should start with 2 cameras. If you find occlusion causes tracking problem, consider adding more.

No, it must be RGB camera.


Upper bodyとLower bodyで分けているのは、2次元のキャラクターは一般に生身の人間より足が長いので、上半身と下半身で分けてスケールを設定しないとどうやっても合わないからです…。（なので、Upper bodyとLower bodyの比は適用したいキャラクターに依存します）