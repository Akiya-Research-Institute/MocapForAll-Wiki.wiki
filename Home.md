Coming soon!
![aaa](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/%E3%82%A2%E3%82%A4%E3%82%B3%E3%83%B3.ico)
#目次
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
## 万人のためのモーションキャプチャシステム
### 特別な装置不要
### ミドルクラスのPCでリアルタイム
### 安い（9999円）
## MocapForAllでできること
### リアルタイムかつ正確なモーションキャプチャ
### VMTによるSteamVR連携
### VMCプロトコルによるアプリ連携
### UE4, UE5, Unityへのデータ連携
### BVH形式での書き出し

# MocapForAllのインストール方法
## ダウンロード方法
### 無料試用版
### 有料版
## インストール方法
### 手動でのインストール
#### 本体
#### 付録
##### TemsorRTのインストール
### ネットーワークインストーラでのインストール
## アップデート方法
### 手動でのアップデート
### ネットーワークインストーラでのアップデート

# 使い方１：モーションキャプチャするための準備編
## カメラの用意
### どんなカメラがいいの？
#### ウェブカメラ or スマホ
#### 視野角、フレームレート、画像サイズ
### どんなカメラ配置がいいの？
#### 垂直方向：胸～目線の高さ
#### 水平方向：正面左右45° + α
#### カメラ台数と精度、負荷
## カメラ校正
### カメラ校正とは？
#### 内部パラメータ：カメラ自体の情報
#### 外部パラメータ：カメラの位置情報
### ARマーカの準備
#### 印刷はできるだけ大きく
#### 印刷されたサイズを測る
### カメラの接続
#### カメラ制御ライブラリによる挙動の違い
### 内部パラメータのカメラ校正手順
### 外部パラメータのカメラ校正手順
#### 各方法の違いとおすすめの運用
#### 方法１：ChArUcoボードを使う方法（標準）
#### 方法２：ArUcoクラスターを使う方法
#### 方法３：Diamondクラスターを使う方法
#### 方法４：体の動きを使う方法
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
## 仮想カメラが認識されません
## モノクロのカメラは使えますか
## ARマーカが認識されません
## 外部パラメータのカメラ校正がうまくいきません
## カメラ校正をしてもモーションキャプチャができません
## 複数人のキャプチャに対応していますか？
## VMTが動きません
## VMTの動きがおかしいです
## Serial numberの入力欄がありません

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