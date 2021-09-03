# Table of contents

- [What is MocapForAll?](#What-is-MocapForAll)

- [How to install MocapForAll](#How-to-install-MocapForAll)

- [How to use 1: Preparations to capture motion](#How-to-use-1-Preparations-to-capture-motion)
  - [Get cameras](#Get-cameras)
  - [Calibrate cameras](#Calibrate-cameras)
  - [Settings on the app](#Settings-on-the-app)
  
- [How to use 2: Export captured motion](#How-to-use-2-Export-captured-motion)
  - [Use in SteamVR via VMT](#Use-in-SteamVR-via-VMT)
  - [Use in other apps via VMC protocol](#Use-in-other-apps-via-VMC-protocol)
  - [Save as BVH files](#Save-as-BVH-files)
  - [Examples to use in UE4, UE5, Unity](#Examples-to-use-in-UE4-UE5-Unity)

- [How to use 3: Other settings](#How-to-use-3-Other-settings)

- [FAQ](#FAQ)

- [Known issues](#Known-issues)

 

# What is MocapForAll?

## Motion capture software for everyone
<img src="App-Demo.gif" alt="App-Demo" style="zoom:80%;" />

### No special equipment required

You can capture human motion if you have the followings:

- a middle range PC
- 2 or more webcams
- a room of about 2.5m x 2.5m

You can use regular webcams like the ones used in video conferences. You can also use apps that turns your smartphones or tablets into webcams.

### Realtime with a middle range PC
For examples, it runs at 

- around 17 fps on Surface Pro 7 which does not have a dedicated GPU
- 30 to 60 fps on GTX 1080 Ti

### Cheap (JPY9999)
An option for projects with limited budgets, such as indie games, indie films, or education.
## What you can do with MocapForAll
You can output captured motion to the network via VMT protocol(\*1) and [VMC protocol](https://protocol.vmc.info/) in real time(\*2). Also, you can save the captured motion to files in BVH format.

> (\*1 The "VMT protocol" here refers to the message format used in the communication of [Virtual Motion Tracker] (https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/). The official HP of Virtual Motion Tracker does not use the word "VMT protocol", but MocapForAll uses the word "VMT protocol" for convenience.)
>
> (\*2 Both VMT protocol and VMC protocol use UDP/OpenSound Control.)
>

By using these, you can do the followings, as well as  you can even create your own programs to receive data since the output specifications are open to public.

<img src="App-Overview.png" alt="App-Overview" style="zoom: 80%;" /> 

### Use in SteamVR via Virtual Motion Tracker
Through [Virtual Motion Tracker](https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/), the capture motion can be used as virtual trackers in applications running on SteamVR.

### Use in UnrealEngine4, UnrealEngine5, Unity

You can send the captured motion to UnrealEngine4, UnrealEngine5, or Unity for game development or video production.  
Plugins for linking data directly to UE4, UE5, or Unity are available [here](https://booth.pm/ja/items/3026430).  
In addition, as described in [Use in other apps via VMC protocol](#Use in other apps via VMC protocol), it is also possible to link by EVMC4U and VMC4UE using VMC Protocol.

### Use in other apps via VMC protocol

You can send the captured motion to various applications via the VMC protocol. The following are confirmed to work:

- Sending tracker to [VirtualMotionCapture](https://vmc.info/)
- Sending bones to [VSeeFace](https://www.vseeface.icu/), and receiving facial expression morphs from VSeeFace
- Sending bones and facial expression morphs to [EVMC4U](https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity)
- Sending bones and facial expression morphs to [VMC4UE](https://github.com/HAL9HARUKU/VMC4UE)

### Export in BVH format

You can save the captured motion as BVH files. It can be used with Blender etc.

# How to install MocapForAll
## How to download
### Free trial version
Free trial version is available at BOOTH:  
https://akiya-souken.booth.pm/items/3026474

Before purchase, it is required to try free version and confirm that the software works without problems in your environment.   
In this free version, there are limitations on data export functions.  

- Data sending via VMT protocol and VMC protocol stops and restarts every 10 seconds
- Maximum frames in a BVH file is limited to 300

### Paid version
Before purchase, please read and accept the terms and conditions from the following link.  
If you agree, you can get your purchase password and proceed to the purchase page at BOOTH.  
https://vrlab.akiya-souken.co.jp/product#buy

You need a pixiv account to purchase at BOOTH.

## How to install
You can install MocapForAll [manually](#Manual-installation) or by using [network installer](#Installation-by-Network-Installer).  

### Manual installation

#### Main files
1. Download and unzip "MocapForAll_Full_vN.N.N.zip"
2. Execute MocapForAll.exe in "MocapForAll_Full_vN.N.N" folder
3. If the "UE4 Prerequisites" installation screen is displayed, install it.

#### Appendix (Optional)

 If you do not need the functions in Appendix, you can skip this step.  
There are four types of Appendix as follows:

- Appendix1：Precision mode  
  Adds "Precision" mode for precise motion capture. Since the CPU / GPU usage is very high, it is not recommended to use with VR apps at the same time.
- Appendix2：HDRI maps  
  Adds maps which use HDRI images from [HDRI Haven](https://hdrihaven.com).  
- Appendix3：MetaHuman character  
  Adds a character created by Epic games' MetaHuman Creator. Used to test motion capture on MocapForAll.
- Appendix4：TensorRT mode  
  Adds "GPU_TensorRT" mode which provides GPU acceleration on supported NVIDIA GPUs. As described below, CUDA, cuDNN, and TensorRT need to be installed. (In most cases, the standard "GPU_DirectML" mode will suffice.)

##### How to install Appendix
1. Download and unzip "AppendixN_xxxxx_yyyyy.zip".
2. Overwrite "MocapForAll_Full_vN.N.N\MocapForAll" with "AppendixN_xxxxx_yyyyy\MocapForAll".
3. If you install "Appendix4_TensorRT_mode", follow the steps below.

##### Installation of TensorRT
<details>
<summary>Details</summary>

This section is only for enthusiasts who want to improve performance even by 1ms/frame.  
（Using GTX1080Ti in our dev env, TensorRT has better performance than DirectML by 1ms/frame/camera in Precision mode, for example.)    
Requires an Nvidia GPU that supports CUDA, cuDNN, and TensorRT.    
RTX30** series is not supported.   

1. Install [CUDA 11.0.3](https://developer.nvidia.com/cuda-11.0-update1-download-archive?target_os=Windows&target_arch=x86_64&target_version=10&target_type=exenetwork)   
    Please note that the installer may fail to install the NVIDIA driver. In that case, please install the latest NVIDIA driver manually.    
    <img src="https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/images/CUDA.png" alt="CUDA" style="zoom:80%;" />  
2. Download and unzip [cuDNN v8.0.2 (July 24th, 2020), for CUDA 11.0](https://developer.nvidia.com/rdp/cudnn-archive)  
    <img src="https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/images/cuDNN.png" alt="cuDNN" style="zoom:50%;" />  
3. Overwrite the following folders  
    * C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\bin
    * C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\include
    * C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0\lib  
    
    with unzipped  
    
    * cudnn-11.0-windows-x64-v8.0.2.39\cuda\bin
    * cudnn-11.0-windows-x64-v8.0.2.39\cuda\include
    * cudnn-11.0-windows-x64-v8.0.2.39\cuda\lib  
    
4. Add an environment variable "CUDNN_PATH", and set its value to "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.0".  
5. Download and unzip [TensorRT7.1.3.4](https://developer.nvidia.com/nvidia-tensorrt-7x-download)
    Note that a Nvidia account is required.  
    <img src="https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/images/TensorRT.png" alt="TensorRT" style="zoom:50%;" />  

6. Add the path of lib folder in that to the environment variable "PATH", for example "C:\Program Files\NVIDIA GPU Computing Toolkit\TensorRT-7.1.3.4\lib"  

7. Add an environment variable "ORT_TENSORRT_ENGINE_CACHE_ENABLE" and set its value to "1".  

8. Add an environment variable "ORT_TENSORRT_CACHE_PATH" and set its value to any path where you want to save the cache files, for example "C:\temp".  

    （(For other options of TensorRT, see [this](https://www.onnxruntime.ai/docs/reference/execution-providers/TensorRT-ExecutionProvider.html#configuration-options)） 　
    （Your environment variables will be something like this）  

  ![Install-TensorRT-EnvironmentVariables](Install-TensorRT-EnvironmentVariables.png)    
  ![Install-TensorRT-EnvironmentVariables2](Install-TensorRT-EnvironmentVariables2.png)  

​    （Your environment variable "Path" will be something like this）  
  ![Install-TensorRT-EnvironmentVariables-Path](Install-TensorRT-EnvironmentVariables-Path.png)  

</details>

### Installation by Network Installer
1. Download and unzip "Network_Installer_-_MocapForAll_Full_vN.N.N.zip".

2. Execute "Network_Installer_-_MocapForAll_Full_vN.N.N.exe".

3. Select the required Appendix. See [Appendix](#Appendix-optional) for the contents.

   To use "Appendix4_TensorRT_mode", see [Installation of TensorRT] (#Installation-of-TensorRT) and install the required software.

4. Run MocapForAll from the Start menu or MocapForAll.exe in the installation path.

5. If the "UE4 Prerequisites" installation screen is displayed, install it.

## How to update

### Manual update

1. Download and unzip (decompress) "MocapForAll_Full_vN.N.N.zip".
2. Overwrite the old version of "MocapForAll_Full_vM.M.M" with "MocapForAll_Full_vN.N.N".

### Update by Network Installer

Same as installation.

If you wan to reduce the data size to download, please select only "Main Files" in "Select Components" screen without selecting "Appendix" and execute installation.   
Since the installer does not delete files, the previous Appendix remains .  
After that, Appendix will be treated as not installed on the "Select Components" screen of the installer, but this cause no problem.

# How to use 1: Preparations to capture motion

## Get cameras
You need webcams that can be connected to the PC with MocapForAll installed.  
To use smartphones or tablets, use apps that turns your smartphones or tablets into webcams, such as [DroidCam](https://www.dev47apps.com/) or [Iriun](https://iriun.com/).   

### What kind of camera should I use?
#### Webcams or smartphones
There is no quantitative data on which is more accurate when using a webcam or smartphone. It is best to actually plug and test your device.  
When using battery-powered equipment such as smartphones, be careful not to run out of battery.  
For your information, all official videos of MocapForAll are taken using wirelessly connected Android smartphone and tablet, except those that state  wired cameras are used.

#### Wired or wireless
The delay of motion capture by MocapForAll mainly consists of the time it takes for the camera image to be transferred to the PC.
Wired cameras often have less delay than wireless cameras. Also, keep in mind that delays tend to increase when using apps that turn smartphones into webcams or virtual cameras.
To use with VR devices, it is recommended to make the delay as small as possible.

#### FOV, frame rate, image size
- The wider the **FOV**, the wider the space for motion capture. However, MocapForAll calculates the 3D position with a simple pinhole camera model, so if the image is distorted like a fisheye lens, the movement cannot be captured correctly. A camera with low distortion and a wide FOV is most suitable. Some people use 120 degree FOV cameras, and it seems they work very well.  
- If the **frame rate** is low, that value can be a bottleneck in the frame rate of the capture. Considering the performance of your PC, get cameras with a higher frame rate than that of your desired capture result. The performance of MocapForAll itself is, using GTX1080Ti for example, about 60fps when MocapForAll is operated alone, and about 20fps when used with VR at the same time.   
- **Image size** does not contribute much to the precision of the capture of body movement. About 640x480 pixels is enough. This is due to the pipeline of the image processing: firstly the image is cropped around the person in the image and then reduced to, for example, 256x256 pixel to input to the AI. However, when capturing hands and faces, the same processing is performed for small areas such as hands and faces, so the larger the image size (and resolution), the better the accuracy. We usually use cameras with image sizes around HD.

### Where should I put cameras?
Put cameras where they can see your whole body as well as the following conditions are satisfied:

#### Vertical position: chest to eye level
It is recommended to place the camera at the height between your chest and your eyes.  
If the camera is looking up or down too much, the accuracy tends to be poor. 

#### Horizontal position: 45° left and right from front
It is recommended to place the camera at 45 degree left and right from the front of the captured person.  
If the capture target and the two cameras are positioned in a straight line, the accuracy tend to be poor because the depth information is insufficient.  
This is an example of our camera placement:  

  <img src="https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/blob/main/images/camera_placing.png?raw=true" alt="カメラの設置位置" style="zoom: 50%;" />  



### Number of the cameras

By increasing the number of cameras, the occlusion is reduced, so it is expected to improve the accuracy. However, there is no quantitative data on this.    
Since the CPU / GPU usage increases almost in proportion to the number of cameras, increasing the number of cameras will reduce the frame rate of the capture depending on the performance of your PC.  
We recommend that you start with two cameras and consider adding more cameras if you find that occlusion cause problems.  

（参考）  
[Capture a person sitting in a chair - with 2 cameras](https://twitter.com/i/status/1397023364623998977)  
[Capture a person sitting in a chair - with 4 cameras](https://twitter.com/i/status/1397121208257110019)  



## Camera calibration
### What is camera calibration?
Camera calibration is the process of obtaining information about the relationship between positions in the camera image with positions in the real world. This section describes the concept of what you are doing with camera calibration and some tips.

In camera calibration in MocapForAll, the following 2 types of information are obtained:

- Intrinsic parameters (Characteristics of the camera itself)
- Extrinsic parameters (Position of the camera in the real world)

#### What is intrinsic parameters?
Intrinsic parameters are the focal length *f* of the lens and the position of the optical axis *Cx, Cy*, which describes the **characteristics of the camera itself**.  
These are unique to the camera (lens) and basically do not change. Therefore, **once you get them correctly, you don't need to get them again.**  
Mathematically, it is represented by a matrix that describes the relationship between "positions in the camera image" and "positions in the camera coordinate". This is the matrix displayed on the app screen.  
![Camera-Calibration-Intrinsic-Equation](Camera-Calibration-Intrinsic-Equation.png)  

![Camera-Calibration-Intrinsic-Geometry](Camera-Calibration-Intrinsic-Geometry.png)  

##### Notes on autofocus
If you use a camera with autofocus, keep in mind that as the focus changes, the focal length changes, so the intrinsic parameter also changes.  
In our experiences, it does not cause much problems when using regular webcams or mobile phones, but if high accuracy is not obtained, you may be need to suspect camera autofocus.  

#### What is extrinsic parameters?
Extrinsic parameters are **the position and the orientation of the camera in the real world**.  
In theory, once the camera is completely fixed in your room, it can be treated as a fixed value. But in practice, it sometimes shifts little by little over time. So, **it is recommended to obtain it again every time you start using MocapForAll**.   
Mathematically, it is represented by a matrix that describes the relationship between "positions in the camera coordinate" and "positions in the world coordinate". This is the matrix displayed on the app screen.

![Camera-Calibration-Extrinsic-Equation](Camera-Calibration-Extrinsic-Equation.png)  

![Camera-Calibration-Extrinsic-Geometry](Camera-Calibration-Extrinsic-Geometry.png)  

##### 4 methods to get extrinsic parameters
In MocapForAll, there are 4 methods to get extrinsic parameters. Please note that the preparation and execution procedures are different for each.

|  Method  |  Accuracy  |  Ease of preparation  |  The size of the usable space  | 　Comment  |
| ---- | ---- | ---- | ---- | ---- |
| 1. Method using ChArUco board |  :thumbsup::thumbsup::thumbsup:  |  :thumbsup:  |  :thumbsup:  | The most accurate, but requires a little work to prepare. **I think this is the easiest way in the long run.** |
|  2. Method using ArUco cluster  |  :thumbsup::thumbsup:  |  :thumbsup::thumbsup:  |  :thumbsup::thumbsup:  | This is a method with good accuracy and easy preparation. **For beginners, I recommend that you try this method first.** |
| 3. Method using Diamond cluster |  :thumbsup::thumbsup::thumbsup:  |  :skull:  |  :thumbsup::thumbsup::thumbsup:  | This method allows capturing in a large space with many cameras by measuring the relative positions of multiple markers, though It takes time to prepare. |
|  4. Method using human motion  |  :thumbsup:  |  :thumbsup::thumbsup::thumbsup:  |  :thumbsup::thumbsup:  | This method allows capturing in an environment where the marker cannot be printed or placed (for example, outdoors). |



### カメラ校正の準備1：ARマーカの印刷
カメラ校正を行うためには、「位置がわかっている現実世界の座標がカメラ画像上でどこにあるか」を知る必要があります。そこで、下記に述べる「特定の画像」を実際に使うカメラで撮影してもらい、その撮影結果から上述のカメラの情報をアプリ側で算出する、ということを行います。  
この節では、カメラ校正の準備として、これらの画像を印刷していきます。

#### 内部パラメータの取得で使う画像の印刷
[この画像](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/resources/calibration/IntrinsicCalibration.png)を使います。  
まだカメラを部屋の中で固定していない場合は、印刷は不要です。この画像をPCのディスプレイに表示して使います。  
すでにカメラを固定済みの場合は、上記の画像をA4程度の大きさで印刷してください。大きさは厳密である必要はありません。ダンボールなどに貼り付けて平面の状態を保てるようにしておいてください。  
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
    ![Camera-Calibration-Extrinsic-Marker-Aruco](Camera-Calibration-Extrinsic-Marker-Aruco.jpg)  
3. Diamondクラスターを使うやり方  
    [このzip](https://github.com/Akiya-Research-Institute/MocapForAll-Wiki/raw/main/resources/calibration/DiamondMarkers.zip)にある"diamondMarker0.png"およびそれ以降を使います。「1.ChArUcoボードを使うやり方」と同様に、A2以上のサイズで印刷してください。 ![Camera-Calibration-Extrinsic-Marker-Diamond](Camera-Calibration-Extrinsic-Marker-Diamond.jpg)
4. 人の動きを使うやり方  
    特に準備するものはありません。



### カメラ校正の準備2：マーカのサイズの計測
外部パラメータの取得で使う画像については、実際に印刷された画像のサイズを測る必要があります。これがキャプチャされた動きのスケールの基準になります。  
先に説明した[外部パラメータの取得の4つの方式](#外部パラメータの取得の4つの方式)により、下記の通り計測する箇所が異なります。  

1. ChArUcoボードを使うやり方  
![Which_side_to_measure_-_ChArUco_board](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_ChArUco_board_(default).png)   
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > **ChArUco board** [m]」に入力します。単位はメートルです。  
![Which_side_to_measure_-_ChArUco_board](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Settings-Calibration.png)   

2. ArUcoクラスターを使うやり方  
![Which_side_to_measure_-_ArUco_marker](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_ArUco_marker.png)  
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > **ArUco marker** [m]」に入力します。単位はメートルです。

3. Diamondクラスターを使うやり方  
![Which_side_to_measure_-_Diamond_marker](https://raw.githubusercontent.com/Akiya-Research-Institute/MocapForAll-Wiki/main/images/Which_side_to_measure_-_Diamond_marker.png)  
上記の赤矢印の長さを測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > **Diamond marker** [m]」に入力します。単位はメートルです。

4. 人の動きを使うやり方  
自身の身長を測ります。計測結果をMocapForAllの「Settings > Calibration > Maker size (affects to coord. scale) > **Human hight** [m]」に入力します。単位はメートルです。


### カメラの接続
少なくとも2台のカメラをPCに接続します。  
MocapForAllのウィンドウ上部の「Add camera」ボタンを使用するカメラの数だけクリックします。  
「Camera:」の横のプルダウンボックスを選択し、接続したカメラを探します。   
 ![Camera-Add](Camera-Add.gif)

「Image size」横のボックスにサイズを入力し「Apply」をクリックすると、カメラの画像サイズを変更できます。（カメラが指定された画像サイズをサポートしている必要があります。）
カメラの画像サイズの変更に失敗することがありますが、その場合はカメラを閉じてから少し待って、再度お試しください。

画像の左右反転ができます。一部のカメラはデフォルトで画像が鏡像になっていることに注意してください。画像が鏡像になっているとARマーカが読み込めません。

画像の回転ができます。キャプチャ開始時点は人が真っすぐ立っている画像でなければ認識できないので、カメラの設置状況に合わせて画像を適切に回転しておいてください。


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
カメラ校正が完了すると、アプリの画面上に内部パラメータが表示され、「Intrinsic  ☑Calibrated」となります。

![Camera-Calibration-Intrinsic-Execution](Camera-Calibration-Intrinsic-Execution.gif)　

完了したら「Save」からカメラ校正結果を保存しておきます。

### 外部パラメータのカメラ校正手順

先に説明した[外部パラメータの取得の4つの方式](#外部パラメータの取得の4つの方式)により、手順が異なります。

1. ChArUcoボードを使うやり方  
    [外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を床に置きます。これがモーションキャプチャの原点になります。  
    床に置いた画像が見える場所にカメラを設置します。  
  
    MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**ChArUco board (default)**」を選択します。
    「Camera > Calibration > Extrinsic」の下の「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「Extrinsic  ☑Calibrated」となります。
  
    マーカの読み取りがうまく実施できない場合は、[マーカをうまく読み取れない場合](#マーカをうまく読み取れない場合)を試してみてください。

    ![Camera-Calibration-Extrinsic-Execution-Charuco](Camera-Calibration-Extrinsic-Execution-Charuco.gif)
    
    
    
2. ArUcoクラスターを使う方法  
    [外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を床に置きます。「arucoMarker0.png」がモーションキャプチャの原点になります。  
    床に置いた画像が見える場所にカメラを設置します。  

    MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**ArUco cluster**」を選択します。
    「Camera > Calibration > Extrinsic」の下の「Scan markers」ボタンをクリックします。マーカの位置関係がスキャンされ、しばらくすると3Dビューポート上にマーカが表示されます。

    マーカがスキャンできたら「Stop scanning」をクリックし、次に「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「Extrinsic  ☑Calibrated」となります。  

    マーカの読み取りがうまく実施できない場合は、[マーカをうまく読み取れない場合](#マーカをうまく読み取れない場合)を試してみてください。

    ![Camera-Calibration-Extrinsic-Execution-Aruco](Camera-Calibration-Extrinsic-Execution-Aruco.gif)
    
    
    
3. Diamondクラスターを使う方法  
    [外部パラメータの取得で使う画像の印刷](#外部パラメータの取得で使う画像の印刷)で印刷した画像を、カメラのフレームに収まる程度の距離をおいて配置します。同一平面内にある必要はありません。「diamondMarker0.png」がモーションキャプチャの原点になるので、これは床面に置きます。

    MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**Diamond cluster**」を選択します。

    任意のカメラの一つで「Camera > Calibration > Extrinsic」の下の「Scan markers」ボタンをクリックします。そのカメラで、「diamondMarker0.png」を映します。次に「diamondMarker0.png」といずれかのマーカを同時に映してしばらくその状態を維持します。しばらくすると「diamondMarker0.png」を原点としてもう一つのマーカの位置が確定し、当該マーカが3Dビューポート上に表示されます。

    位置が確定済みのマーカと位置が未確定のマーカについて、上記の作業を繰り返し、全マーカの位置が確定したら「Stop scanning」をクリックします。

    位置が確定済みのマーカが映る位置にカメラを設置し、「Camera > Calibration > Extrinsic」の下の「Start」ボタンをクリックします。キャリブレーションが完了すると、外部パラメータが表示され、「Extrinsic  ☑Calibrated」となります。  

    ![Camera-Calibration-Extrinsic-Execution-Diamond](Camera-Calibration-Extrinsic-Execution-Diamond.gif)



4. 体の動きを使う方法  
    少なくとも二つのカメラが同時に人を映せるようにカメラを設置します。

    MocapForAllで「Settings > Calibration > Extrinsic calibration method」で「**Human motion**」を選択します。  
    また、ハードウェアが対応していれば、「Settings > General > Run DNN on」を「**GPU_DirectML**」にします。（AppendixのTensorRTモードをインストール済みの場合は「GPU_TensorRT」でもOKです）  
    ハードウェアの性能が許せば、「Settings > General > Prioirty on」を「**Speed**」に設定します。（AppendixのPrecisionモードをインストール済みの場合は「Precision」でもOKです）

    **ウィンドウ上部の「Start calibration」ボタン**をクリックし、全身がカメラに映る場所を歩き回ってください。  
    カメラに同時に映る人体の関節位置からカメラの相対位置が決定され、一つ目のカメラを基準にして外部パラメータが決定されます。全カメラの外部パラメータが決定され、「☑Calibrated」となったら、ウィンドウ上部の「Stop calibration」をクリックします。  
    
    最後に、次に説明する[マーカをうまく読み取れない場合](#マーカをうまく読み取れない場合)と同じように、ウィンドウ上部の「Find Ground」ボタンをクリックして適当に歩きまわり、カメラの絶対位置を決定します。
    
    ![Camera-Calibration-Extrinsic-Execution-Human](Camera-Calibration-Extrinsic-Execution-Human.gif)
    



#### マーカをうまく読み取れない場合

マーカの位置がキャプチャ結果の高さゼロの面となるため、基本的にマーカは床に置くことを推奨していますが、カメラの性能や配置によっては床においたマーカを読み取ることが難しい場合があります。

そのような場合、**マーカを壁に掛けてカメラ校正を行い、床面の位置はあとから調整**することができます。

手順：
- 印刷した画像を「床に置き」となっているところを「**適当な壁に掛け**」に読み替えてカメラ校正を実施します。
- ハードウェアが対応していれば、「Settings > General > Run DNN on」を「**GPU_DirectML**」にします。（AppendixのTensorRTモードをインストール済みの場合は「GPU_TensorRT」でもOKです）  
  ハードウェアの性能が許せば、「Settings > General > Prioirty on」を「**Speed**」に設定します。（AppendixのPrecisionモードをインストール済みの場合は「Precision」でもOKです）
- ウィンドウ上部の「**Find Ground**」をクリックし、全身が複数のカメラに映る場所を歩き回ります。しばらくすると、自動的に床面の位置が調整されます。

![Camera-Calibration-Extrinsic-Execution-FindGround](Camera-Calibration-Extrinsic-Execution-FindGround.gif)

#### カメラ校正結果の確認

[カメラ校正の準備2：マーカのサイズの計測](#カメラ校正の準備2：マーカのサイズの計測)で正しい値を入力していれば、3Dビューポート上でカメラの位置を確認できます。視点の移動方法は、[視点の移動](#視点の移動)を参照してください。

カメラが床より下の位置に表示される場合がある可能性があることに注意してください。（この場合、カメラ校正が失敗しています）

### カメラ校正結果の保存と読み込み

カメラ校正が完了したら、「Camera > Calibration > Intrinsic」と「Extrinsic」の下の「Save」から、各カメラの校正結果を保存しておきます。保存した結果は「Load」から読み込むことができます。

また、ウィンドウ上部の「Save All Cameras」ボタンと「Load All Cameras」ボタンをクリックして、カメラ設定全体を保存およびロードできます。
「Save All Cameras」では、カメラの選択はプルダウン内の何番目かという情報で保存されることに注意してください。 PCからカメラを取り外すと、プルダウン内のカメラの順序が変わり、カメラを正しくロードできなくなります。

![Camera-Calibration-Save](Camera-Calibration-Save.gif)



## アプリ上での調整

前節までの作業に加え、アプリ上でいくつかのパラメータを調整する必要があります。

### 視点の移動

これ以降の操作を行う前提として、MocapForAll上で視点を移動するには、WASDキーとマウスのドラッグを使用します。
また、画面の最大化は、F11キーでオンオフできます。

<img src="App-wasd.png" alt="App-wasd" style="zoom:50%;" />　

### スケールの調整

![Settings-Coordinates-Scales](Settings-Coordinates-Scales.png) 

ウィンドウ上部の「Start capture」をクリックし、二つ以上のカメラに全身を映すと、モーションがキャプチャされます。
キャプチャ結果を観察し、下記の通りスケールを適切に調整することで、キャラクターに動きが正しく反映されるようにしていきます。　

Virtual Motion TrackerおよびVRアプリと組み合わせて使用する場合は、後述の[SteamVRとMocapForAllの座標合わせ](#SteamVRとMocapForAllの座標合わせ)でスケールも併せて調整するので、ここでの調整は適当でOKです。

なお、上半身と下半身でスケールを分けているのは、2次元のキャラクターは一般に生身の人間より足が長いので、上半身と下半身を分けないと生身の人間のサイズと合わないからです。（そのため、上半身と下半身のスケールの比は適用したいキャラクターに依存します）

#### 下半身のスケール

腰、股関節、膝、足の位置に影響します。また、体全体の位置（root位置）もこのスケールに従います。

- キャラクターが常にしゃがんでいる場合： 「Settings > Coordinates > Scale > Lower body」の値を増やします。
- キャラクターが宙に浮いている場合： 「Settings > Coordinates > Scale > Lower body」の値を減らします。

#### 上半身のスケール

胸、首、頭、肩、肘、手、指の位置に影響します。

- キャラクターの肩が常に下を向いている場合： 「Settings > Coordinates > Scale > Upper body」の値を増やします。
- キャラクターの肩が常に上を向いている場合： 「Settings > Coordinates > Scale > Upper body」の値を減らします。

### 動きの加工の調整

![Settings-AnimationPostProcess](Settings-AnimationPostProcess.png) 

キャプチャされた動きは、下記の加工がされたうえで画面に表示されます。好みに応じてそれらの調整を行います。　

#### 足の強制接地のオンオフ

足が地面にめり込んだり、地面から浮いたりしてしまわないよう、足が地面の近くにある場合はその位置を自動的に調整する機能があります。

- **足の接地感を重視**する場合は、「Settings > Animation Post Process > Force feet grouded」を**オン**にして上記機能を使用することをおすすめします。
- **脚全体の動きを重視**する場合は、「Settings > Animation Post Process > Force feet grouded」を**オフ**にして上記機能を使用しないことをおすすめします。

なお、「Settings > Data export > VMT protocol > Send tracking points」をオンにしたときに送信されるデータは、上記の位置調整が適用される前のものです。（つまり、**VMTでVRアプリと組み合わせて使用する場合は、ここでの設定は関係ありません**）
上記以外の外部送信データは、上記の位置調整が適用された後のものです。

足がどれくらい地面に近い場合にこの位置調整が適用されるかは、「Settings > Coordinates > Scale > Lower body」に応じて自動的に設定されます。
[カメラ校正の準備2：マーカのサイズの計測](#カメラ校正の準備2：マーカのサイズの計測)が適切に行われず、上記「Lower body」に大きな値を設定してしまっていると、足が全く地面から離れなくなることがあります。その場合は、[カメラ校正の準備2：マーカのサイズの計測](#カメラ校正の準備2：マーカのサイズの計測)と[外部パラメータのカメラ校正](#外部パラメータのカメラ校正手順)を再度実施するか、「Force feet grouded」をオフにしてください。

#### スムージングの調整

キャプチャした動きを、時系列に沿ってスムージングする機能があります。
外部送信できる各種データは、全てこのスムージングが適用された後のものです。

##### スムージングのオンオフ

通常オンの状態で使用しますが、キャプチャ結果を利用するアプリケーションで独自にスムージングを行う場合は、MocapForAll側でのスムージングをオフにすることがあります。
「Settings > Animation Post Process > Smoothing on body」および「Smoothing on finger」「Smoothing on facial expression」で、体、指、表情へのスムージングのオンオフを設定できます。

##### スムージングの強度の変更
スムージングの強度を変更することもできます。
###### スムージングのしくみ
スムージングには[1€フィルタ](http://cristal.univ-lille.fr/~casiez/1euro/)を使用しています。1€フィルタとは、端的に表現すると「速さに比例してカットオフ周波数が増加するローパスフィルタ」です。通常のローパスフィルタは、ノイズを抑えようとすると機敏な動きへ追随することができなくなってしまいますが、1€フィルタでは、**機敏な動きに対してはノイズ抑制を緩くしてやることで、低速でのノイズを抑えつつ機敏な動きへの追従性も確保する**ことができます。

下記の3つの項目を調整することができます。

- fc0: 速さゼロにおけるカットオフ周波数。**これが小さな値であるほど、低速でのノイズが抑制されます**。
- Beta: 速さに比例してカットオフ周波数がどれだけ増加するか。**これが大きな値であるほど、機敏な動きに追随できます**。
- fcv: 速さに対するカットオフ周波数。速さに対しては、この値で指定されるカットオフ周波数を持つ通常のローパスフィルタが適用されます。

###### スムージングの強度の調整手順
- キャプチャを開始し、まず、体を動かさず真っすぐ立った時のノイズを観察します。ノイズが気になる場合は、fc0を減らします。

- ノイズが十分抑えられたら、次に、キャプチャ目的に応じた適当な速さで体を動かします。動きに追随できていない場合は、Betaを増やします。

### 負荷対策

使用するPC環境と用途にあわせて、負荷を下げるよう設定します。

![Settings-General+Performance](Settings-General+Performance.png)  

#### フレームレートの確認

- 「Settings > Performance > Show frame rate」を**オン**にすると、現在のフレームレートがウィンドウ下部に表示されます。 

#### CPUよりGPU

MocapForAllではAIを使って人の姿勢を推定しています。AIの計算は、多くの場合、CPUよりGPUを使う方が高速です。
「Settings > General > Run DNN on」から、CPUを使うかGPUを使うかを選択できます。また、GPUが複数ある場合は、どのGPUを使うかも選択できます。

GPUを使う場合、二つの選択肢があります。TensorRTは環境準備が大変かつ読み込み時間が長く、それでいて見返りが少ないため、多くの場合「**GPU_DriectML**」 の使用をおすすめします。

- GPU_DriectML
  DirectMLは、DirectX12対応GPUでGPUアクセラレーションを可能にします。使用可能なハードウェアの例は次の通りです。
  - NVIDIA Kepler（GTX 600シリーズ）以降
  - AMD GCN 1st Gen（Radeon HD 7000シリーズ）以降
- GPU_TensorRT
  TensorRTは、サポートされているNVIDIA製GPUでGPUアクセラレーションを可能にします。
  これを使用するには、CUDA、cuDNN、およびTensorRTをインストールした上で、「Appendix4_TensorRT_mode」をインストールする必要があります。詳細は、[TemsorRTのインストール手順](#TemsorRTのインストール)を参照してください。

#### 速度優先モード

「Settings > General > Prioirty on」から、何を優先して実行するかを設定できます。

- 多くの用途で「**Speed**」をおすすめします。
- ノートPCなど性能が低いPCを利用している場合や、非常に重いVRアプリと併用する場合などは、「Speed+」をおすすめします。
- 映像用途等で特に精度よくモーションキャプチャしたい場合には、「Precision」モードを使用します。「[付録](#付録（省略可）)」のAppendix1のインストールが必要です。

#### 描画を減らす

下記の設定により、MocapForAll上での描画を減らし負荷を削減することができます。

- 「Settings > General > Character」で「**Empty**」キャラクターを選択します。
- 「Settings > General > Map」で「**Minimum**」マップを選択します。
- 「Settings > Performance > Set screen percentage to」を**オン**にし、小さな値 (たとえば 30%) を設定します。

#### フレームレートの上限を設定する

- 「Settings > Performance > Limit framerate to:」を**オン**にし、目標とするフレームレート (たとえば 30FPS) を設定します。 
    MocapForAllはこのフレームレートを上限として動作します。



# 使い方２：キャプチャしたモーションの利用編

## VMTによるSteamVR連携
gpsnmeajp様が作成した「[Virtual Motion Tracker](https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/)」と組み合わせて使用することで、MocapForAllでキャプチャした結果を仮想トラッカーとしてSteamVRで使用することができます。
仮想トラッカーを用いることで、例えばVRChatでフルボディトラッキングを実現することができます。

Virtual Motion Tracker は MocapForAll とは別のプログラムであることに注意してください。Virtual Motion Tracker と MocapForAll を一緒に利用して発生したいかなる問題についても、Virtual Motion Tracker の作成者様に問い合わせしないでください。

### Virtual Motion Trackerのインストール

- Virtual Motion Tracker を [セットアップ手順](https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/setup/) の通りにインストールします。
  - (準備中)　~~後述の[SteamVRとMocapForAllの座標合わせ](#SteamVRとMocapForAllの座標合わせ)で[自動調整機能を使う場合](#自動調整機能を使う場合)は、Virtual Motion Trackerは MocapForAll向けに改造したバージョンを使用する必要があります。[こちらからダウンロード](https://github.com/KenjiAsaba/VirtualMotionTracker/releases)し、上記のセットアップ手順と同じ手順でインストールしてください。また、MocapForAllはv1.10以降を使用する必要があります。~~
- 一部のアプリケーションでVMTを利用するには、[コントローラーバンディングの設定](https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/advanced/#how-to-set-the-controller-bainding)を行う必要があります。

### MocapForAllのVMT送信設定

![Settings-DataExport-VMT-SteamVR](Settings-DataExport-VMT-SteamVR.png)  

- 「Settings > Data export > Destination IP address for VMT and VMC」を下記の通り設定します
  - 送信先が同じPCの場合：「127.0.0.1」
  - 送信先が別のPCの場合： 送信先のPCのIPアドレス（コマンドプロンプトを開いて、"ipconfig /all" で確認できます）
- 「Settings > Data export > VMT protocol > Send tracking points」をオンにします
- 「Settings > Data export > VMT protocol > Send tracking points」のポートを「39570」にします
- 「Settings > Data export > VMT protocol > Send tracking points > Tracking points to be sent」の下の必要な箇所をオンにします
  - 例えばVRChatで使用する場合は、「Pelvis」と「Feet」をオンにします
    - 「Pelvis」と「Feet」については、それぞれの左横の「>」をクリックすると、仮想トラッカー位置のオフセットを調整できます。

下記設定については、好みに応じてオンオフを決定してください。まずはオンで試し、動きにこだわりたい場合にオフを試すことをおすすめします。

- 「Settings > Data export > VMT protocol > Send tracking points > As relative position to HMD」

  - **オフ**にすると、各部位の実際のトラッキング位置が、そのまま各部位の仮想トラッカーの位置として使われます。
    - ヘッドマウントディスプレイに対する、各部位の仮想トラッカーの位置情報の**遅延がそのまま見えてしまう**状態になります。  
      (例えば歩き出しは、頭だけが先行し、残りの部位が後からついてくるような見た目になります)
    - 後述の[SteamVRとMocapForAllの座標合わせ](#SteamVRとMocapForAllの座標合わせ)で、**スケールと位置を適切に設定**する必要があります。
      (スケールが一致していない場合、部屋の中での移動に応じてヘッドマウントディスプレイと各部位の水平方向の位置がずれます)

  - **オン**にすると、頭と各部位の相対位置が、ヘッドマウントディスプレイと各部位の相対位置に変換されて仮想トラッカーの位置に使われます。
    - ヘッドマウントディスプレイに対して、各部位の仮想トラッカーの位置情報の**遅延が目立ちにくくなります**。  
      (例えば歩き出しは、頭に連れて各部位が横滑りするような見た目になります)
    - 後述の[SteamVRとMocapForAllの座標合わせ](#SteamVRとMocapForAllの座標合わせ)で、**スケールは適当でOK、位置の設定は不要**になります。

### SteamVRとMocapForAllの座標合わせ

SteamVRでトラッキングされているHMDおよびコントローラの座標系と、MocapForAllでトラッキングされている体の位置の座標系は、そのままでは一致しません。これらを一致させるよう、手動または自動で調整する必要があります。

#### 手動で調整する場合

- 準備
  - MocapForAll ウィンドウ上部の「Start capture」をクリックし、モーションのキャプチャを開始します。
  - ヘッドマウントディスプレイを被り、SteamVR Homeを含むSteamVRで動いているアプリを終了し、SteamVRのデフォルト画面で仮想トラッカーを視認できる状態にします。

- スケールの調整
  - MocapForAllで
    - 「Settings > Data export > VMT protocol > Send tracking points > Tracking points to be sent」の下の「Head」をオンにします。
    - 「Settings > Data export > VMT protocol > Send tracking points > As relative position to HMD」をオフにします。
  - 自分の目線の高さと、「Head」の仮想トラッカーの高さが一致するように、「Settings > Coordinates > Scale > Upper body」および「Settings > Coordinates > Scale > Lower body」の値を設定します。「Upper body」と「Lower body」は基本的に同じ値にします。
  
- 回転の調整
  - MocapForAllで
    - 「Settings > Data export > VMT protocol > Send tracking points > Tracking points to be sent」の下の「Feet」をオンにします。
    - 「Settings > Data export > VMT protocol > Send tracking points > As relative position to HMD」をオンにします。
  - 自分の足を前後に動かし、その動く向きが足元の「Feet」の仮想トラッカーの動く向きと一致するように、「Settings > Coordinates > Coord. rotation」の値を設定します。
  
- 位置の調整

  - MocapForAllで
    - 「Settings > Data export > VMT protocol > Send tracking points > Tracking points to be sent」の下の「Feet」をオンにします。
    - 「Settings > Data export > VMT protocol > Send tracking points > As relative position to HMD」をオフにします。

  - 自分の足の位置と「Feet」の仮想トラッカーの位置が一致するよう、「Settings > Coordinates > Origin position」の値を設定します。

#### 自動調整機能を使う場合

(準備中)  ~~[Virtual Motion Trackerのインストール](#virtual-motion-trackerのインストール)に記載の通り、この機能を使うには、Virtual Motion Trackerが[MocapForAll向けに改造したバージョン](https://github.com/KenjiAsaba/VirtualMotionTracker/releases)である必要があります。また、MocapForAllはv1.10以降を使用する必要があります。~~

- ~~ヘッドマウントディスプレイを被り、SteamVRが起動している状態にします。~~
- ~~SteamVRとMocapForAllの両方でトラッキングが成立する位置に立ちます。~~
- ~~MocapForAllで、ウィンドウ上部の「Align coord. to VR」をクリックします。~~
- ~~適当に歩き回ります。しばらくすると、自動的に「Settings > Coordinates」の値が更新され、SteamVRとMocapForAllの座標が一致した状態になります。~~

![Settings-DataExport-VMT-SteamVR-Align](Settings-DataExport-VMT-SteamVR-Align.gif)　　



## VMCプロトコルによるアプリ連携
### VRMモデル読み込み

- VMCプロトコル連携先と同じVRMモデルを読み込みます。  
  VRMモデルを読み込むには、キャプチャを停止した状態で、VRMファイルをMocapForAllのウィンドウにドラッグ&ドロップしてください。  

<img src="Settings-General-Character-VRM.gif" alt="Settings-General-Character-VRM" style="zoom:50%;" />　　

### モーションデータの送信

![Settings-DataExport-VMC](Settings-DataExport-VMC.png)　　

- 「Settings > Data export > Destination IP address for VMT and VMC」を下記の通り設定します
  - 送信先が同じPCの場合：「127.0.0.1」
  - 送信先が別のPCの場合： 送信先のデバイスのIPアドレス
- 「Settings > Data export > VMC protocol > Send bones」をオンにします
- 「Settings > Data export > VMT protocol > Send bones」のポートを、送信先のポートに合わせて設定します

ボーン（/VMC/Ext/Bone/Pos）としてではなく、トラッカー（/VMC/Ext/Tra/Pos）としてデータを送信したい場合は、下記を設定します。  
（例えば、VirtualMotionCaptureにデータを送信するにはこの設定が必要です）

- 「Settings > Data export > VMC protocol > Send bones > As trackers (/VMC/Ext/Tra/Pos) 」をオンにします

### 表情モーフデータの受信・送信

表情モーフデータを受信するには、下記の通り設定します。

- 「Settings > Data export > VMC protocol > Receive facial morphs」をオンにします
- 「Settings > Data export > VMC protocol > Receive facial morphs」のポートを、送信元のアプリが指定している送信先ポートに合わせて設定します
- 「Settings > Data export > VMC protocol > Receive facial morphs > From other device」を下記の通り設定します。
  - 送信元が同じPCの場合：オフ
  - 送信元が別のデバイスの場合：オン

受信した表情モーフデータは、[モーションデータの送信](#モーションデータの送信)の設定がされていれば、そのまま送信されます。

## BVH形式での書き出し
### ボーン構造はVRM準拠

MocapForAll上でVRMモデルにアニメーションをリターゲットした上で、BVH形式でアニメーションをエクスポートするしくみとしています。  
そのため、BVH形式でのデータ書き出し時は、自動的にVRMを使用するモードに切り替わります。

VRMモデルをお持ちでない場合は、実際にモデルをロードせずに、「Settings > General > Character」で「VRM runtime load」を選択してください。  
ダミーのVRMモデルがバックグラウンドで使用されます。

### BVH形式での書き出し方法

![Settings-DataExport-BVH](Settings-DataExport-BVH.gif)

- 「Settings > Data export > Record to BVH file」を有効にします。
  - 「Settings  > General > Character」が「VRM runtime load」に自動的に設定されます。
- 「Start capture」をクリックすると、BVH形式でのデータ保存が開始されます。
- 「Stop capture」をクリックすると、最終的なBVHファイルが生成されます。
  - 無料試用版の場合は、300フレーム経過時点で自動的にBVHファイルが生成され、データ保存が停止されます。

### 長さの単位はメートル

生成されるBVHファイルのボーンの長さの単位はメートルとしています。読み込み先のアプリケーションで単位を適切に設定してください。

## UE4, UE5, Unityへのデータ連携具体例
### VMTプロトコルでの直接連携プラグイン

VMTプロトコルを用いて、（Virtual Motion TrackerとSteamVRは使わずに）UnrealEngine4, UnrealEngine5, Unityへ直接データを連携するためのプラグインを[こちら](https://booth.pm/ja/items/3026430)で公開しています。

使い方の詳細は下記をご覧ください。

- [UE4版データ受信プラグインの使い方](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE4/wiki)
- [UE5版データ受信プラグインの使い方](https://github.com/Akiya-Research-Institute/MocapForAll-Receiver-Plugin-for-UE5/wiki)
- Unity版：  MocapForAllで下記の通り設定します
  - 「Settings > Data export > Destination IP address for VMT and VMC」を下記の通り設定します
    - 送信先が同じPCの場合：「127.0.0.1」
    - 送信先が別のPCの場合： 送信先のPCのIPアドレス（コマンドプロンプトを開いて、"ipconfig /all" で確認できます）
  - 下記の何れかを設定します。
    - 「Settings > Data export > VMT protocol > Send bones」をオンにし、ポートを送信先に合わせて設定します
    - 「Settings > Data export > VMT protocol > Send tracking points」をオンにし、ポートを送信先に合わせて設定します

### VMC4UE、EVMC4Uによる連携

- [VMCプロトコルによるアプリ連携](#VMCプロトコルによるアプリ連携)に記載の通り、MocapForAllの設定を行います。
- VMC4UE
  - https://github.com/HAL9HARUKU/VMC4UE/wiki に記載の「UE4 の使い方」の通りUE4の設定を行い、UE4上でPlayを実行します。（最後の「VirtualMotionCapture の使い方」は不要）
- EVMC4U
  - https://github.com/gpsnmeajp/EasyVirtualMotionCaptureForUnity/wiki/How-to-use#externalreceiverpack%E3%82%92%E4%BD%BF%E3%81%86%E5%A0%B4%E5%90%88%E3%81%8B%E3%82%93%E3%81%9F%E3%82%93 に記載の「0. Unityを準備する」から「4. 再生して実行」を実施します。

# 使い方３：その他の設定編
## 手と顔のキャプチャ
- 「Settings > General > Capture hand」をオンにすると、指の動きをキャプチャします
- 「Settings > General > Capture face」をオンにすると、顔の表情をキャプチャします

上記はいずれも実験的な機能です。処理負荷が高いこと、精度が低いことに注意してください。

### キャプチャ時のトリミングのサイズ

「Settings > Advanced > Cropping size for hand」「Cropping size for face」から、手と顔のキャプチャ時に画像を切り抜いてAIへの入力とする際のサイズを設定できます。人によって手や顔の大きさが異なるため、この値を調整すると精度が向上することがあります。

### 顔のモーフターゲット名の設定

VRM モデルを使用している場合にのみ、顔のモーフターゲット名を指定することができます。

- 「Settings > Advanced > Specify facial morph target names」をオンにします
- 各モーフターゲットの名前を入力します。

## キャラクターへの視点の追随

- 「Settings > General > Look at character」をオンにすると、視点がキャラクターの動きに追随します

## トラッキング位置の表示・非表示

- 「Settings > General > Draw tracking points」で、トラッキング位置を表す黄色い四角形の表示をオンオフできます

## 言語

- 「Settings > General > Language」で、使用する言語を設定できます。現状、日本語と英語に対応しています。

## 設定のリセット

すべての設定をリセットするには、「C:\Users\【ユーザ名】\AppData\Local\MocapForAll」を削除します。

MocapForAllが何らかの原因で起動しなくなった場合、設定をリセットすると起動することがあります。

# FAQ
## カメラが認識されません

- [カメラ制御フレームワークの選択](#カメラ制御フレームワークの選択)で、UE4 media playerを選択します
  - Image sizeから、異なるフォーマットを指定してみてください
- カメラ制御フレームワークの選択で、Direct Showを選択します
  - カメラの仕様に基づき、適切なImage sizeを指定してください

いずれでも動作しない場合、残念ですがMocapForAllでそのカメラは使用できません。

## 同機種のカメラ複数が認識されません
同機種のカメラをPCに接続する場合、アプリ内のカメラ選択のプルダウン内に一部のカメラが表示されない（検出されない）問題がございます。その場合は表示されないカメラデバイスにレジストリエディタから任意のFriendlyNameを設定すると認識される可能性がございます。  
FriendlyNameの設定・変更の方法はお使いの環境により異なりますので検索等で各自お調べください。レジストリの書換となりますのでバックアップを取るなど対策をお勧めいたします。  

## 仮想カメラが認識されません

OBSに標準で入っている仮想カメラは機能しないことがわかっています。OBS-VirtualCamプラグインをインストールし、[カメラ制御フレームワークの選択](#カメラ制御フレームワークの選択)で、Direct Showを選択してください。

## モノクロのカメラは使えますか
いいえ、このアプリではモノクロのカメラは使用できません。RGBカメラをご使用ください。  
## ARマーカが認識されません

- カメラの画像が鏡像になっていないことを確認してください。
- カメラの画像がARマーカに対してフォーカスが合っていることを確認してください。
- カメラの画像内でARマーカが十分に大きく映っていることを確認してください。
  - ARマーカのサイズを大きく印刷すると解決するかもしれません
  - 外部パラメータのカメラ校正においては、[マーカをうまく読み取れない場合](#マーカをうまく読み取れない場合)を参照してください。

## 外部パラメータのカメラ校正がうまくいきません

[マーカをうまく読み取れない場合](#マーカをうまく読み取れない場合)を参照してください。

## カメラ校正をしてもモーションキャプチャができません
- キャプチャ開始時点は人が真っすぐ立っている画像でなければ認識できません。カメラの設置状況に合わせてカメラ画像を適切に回転してください。
- カメラ校正が完了した二つ以上のカメラから全身が映ることを確認してください。
- 最終的なフレームレートが 4FPS 以下の場合、動作しません。[フレームレートを確認](#フレームレートの確認)してください。

## 複数人のキャプチャに対応していますか？
いいえ、現在のところ1名のみのトラッキングが可能です。そのためカメラには原則1名のみが映るようにしてください。  
## VMTが動きません

VMT Managerでエラーを確認してください。特に、[Room Matrixの設定](https://gpsnmeajp.github.io/VirtualMotionTrackerDocument/trouble/#room-matrix-is-not-set)がされているか確認してください。

## VMTの動きがおかしいです

[SteamVRとMocapForAllの座標合わせ](#SteamVRとMocapForAllの座標合わせ)が適切にされているか確認してください。

## シリアルナンバーの入力欄がありません
最新のMocapForAllをインストールしてください。バージョン1.0以降からHMDのシリアルナンバー入力は不要です。  
## MocapForAllと他のツールとの違い

- OpenPose： 基本的な実装方針は近いですが、ライセンスが大きく異なります。OpenPoseは基本的に研究目的以外での使用ができません。

  

# 既知のバグ
## RTX30xx シリーズで TensorRT モードが動作しません

