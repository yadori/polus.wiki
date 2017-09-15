<br>
作成したプロジェクトを実機で確認していきます。  

真っ暗な画面を左クリックし、左上の「Edit」からメニューが呼び出せれば成功です。  
<br>
<br>
* 実機確認の対象機種  
Windows非VR→WindowsPC  
WindowsVR→Vive  
Android(非VR)→Androidタブレット（Android4系/5系）  
GearVR→GalaxyS7（浦田さんから借用の端末）  
Daydream→ZenFoneAR  
Tango→ZenFoneAR  
<br>
実機確認の際にはそれぞれの端末をPCに接続してビルドします。
<br>
<br>
<br>

## **Windows**  
<br>
<br>
①メニューバーのFileからBuild Settings→Build Settingsに進み、  
Platformを「PC,Mac & Linux Standalone」にします。  

（右横にUnityのマークがついているのが現在選択されているPlatformです）  
<br>
<br>

![buildset](https://user-images.githubusercontent.com/29133489/30474135-99456ee2-9a3d-11e7-8f0f-86c7d996545c.PNG)
<br>
<br>
「PC,Mac & Linux Standalone」意外が選択されていた場合は、  
「PC,Mac & Linux Standalone」をクリックし、Switching Platformを押します。  
<br>
同じくBuild SettingsウィンドウのArchitectureをx86_64に設定します。  
<br>
<br>

②次に、ビルドに設定を切り替えます。  
非VRの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change Standalone  
VRの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change StandaloneVR  
<br>
設定を切り替えた後、ウィンドウ右下ローディングアイコンが消えるまで待ちます。  
<br>
<br>
③任意の場所にビルド先に設定するためのフォルダを新規作成します。  
<br>

④メニューバーのFileからBuild Settings→Build SettingsウィンドウのBuildを押し、  
先ほど作成したフォルダを保存先に選びます。  
<br>

⑤ビルド先のフォルダ内にある、exeファイルを実行し、実機確認を行います。  
<br>
<br>
<br>
<br>

## **Android** 
<br>
<br>

①下記URLからAndroid SDKをダウンロードし、任意のフォルダに入れます。  
保存するフォルダ名のPathは全て半角になるようにしてください。  
<br>
https://drive.google.com/open?id=0B1gAQYCG0dVfdTBxanZ6TU8xODg
<br>
 <br>
 
②JDKをインストールします。  
下記URLからサイトに飛び、「Java SE Development Kit 8u131」のWindows x64をダウンロードしてexeを実行します。  
 <br>
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
<br>
 <br>
 
③Unityを起動し、ビルドツールを設定します。  
メニューバーのEditからPreference→External Toolsを選択します。  
Android項目の  
SDKに①のフォルダPathを入力し、  
JDKに②のインストール先のPathを入力します。  
（インストール先はおそらくC:/Program Files/Java/jdk1.8.x_xxx的な感じ）  
 <br>
 <br>
④ビルド設定を切り替えます。  
メニューバーのFile→Build Settingsから  
PlatfromでAndroidを選択し、ウィンドウ左下の「Switch Platform」を押します。  
<br>
<br>
⑤ビルドに設定を切り替えます。  
非VRの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change Android  
GearVRの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change GearVR  
DayDreamの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change GoogleVR  
Tangoの場合・・・Unity Editorメニューバー→Sentinel→Build Settings→Change Tango  
<br>

設定を切り替えた後、ウィンドウ右下ローディングアイコンが消えるまで待ちます。  
<br>
<br>
 <br>
 
⑥端末をUSBでPCに接続します。  
Build Settingsの「Buld And Run」を選択して実機確認を行います。  
<br>
 <br>
 <br>


