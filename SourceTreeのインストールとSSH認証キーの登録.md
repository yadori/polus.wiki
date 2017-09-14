## **SourceTreeのインストール**
<br>
Githubでのプロジェクト管理はSourceTreeを使って行います。  
 
<br>
<br>
SourceTreeはGitのクライアントツールと呼ばれるものの１つで、  

Gitの操作を簡単にしてくれます。
<br>
以下のリンクからダウンロード及びインストールができます。  

https://ja.atlassian.com/software/sourcetree
<br>
<br>
リンクに飛ぶとATLASSIAN社のSourceTreeのサイトに飛びます。  
下にスクロールしていくと下の画像のようにダウンロードのボタンがあるのでクリックします。

<br>

![source](https://user-images.githubusercontent.com/29133489/30408656-4c15bea4-993b-11e7-900e-efcb9cf0e6f1.PNG)
<br>
<br>

するとSourceTreeSetupのダウンロードが始まります。 
 
ダウンロードが完了したらSourceTreeSetupを起動します。  
NextをクリックしていけばSourceTreeのインストールが完了しますが、  
もし保存場所などを変える場合はここで設定してください。  
<br>
<br>
インストールが完了したSourceTreeを起動します。  
起動すると規約同意画面になるので、同意して続行していきます。
<br>
<br>
<br>
<br>
## **SSH認証キーの登録**

* **Windowsでの手順**
<br>
SourceTreeを起動し、
[ツール]→[SSHキーの作成/インポート]を選択します。

するとPuTTY Key Generatorが起動します。
<br>
<br>

![sourcekey](https://user-images.githubusercontent.com/29133489/30414376-3ce95e0e-995e-11e7-9b8a-2ad397b57691.PNG)
<br>
<br>

次に、PuTTY Key Generatorの一番下のParametersの  
Type of key to generateが"SSH-2 RSA"であることを確認します。  
また、その下のNumber of bits in a generated keyが"1024"であることを確認します。
<br>
<br>
「Generate」をクリックし、鍵の生成を行います。  
プログレスバーが100%になるまでkeyの欄でマウスを適当にぐりぐりします。  
マウスの動きによって乱数が発生し鍵になります。
<br>
<br>
<br>
鍵ができたら  Save private keyをクリックして「秘密鍵」を、  
Save pablic keyをクリックして「公開鍵」を名前を付けて保存します。  
保存場所はしっかり覚えておきましょう。
<br>
<br>
次に、Pageant Key Listに秘密鍵を登録します。  
[ツール]→ [SSHエージェントを起動]を選択します。  
すると、タスクバーに以下の画像のようなPagentアイコンがあるので、これをクリックします。  

<br>

![pagent](https://user-images.githubusercontent.com/29133489/30419332-f226ce98-9970-11e7-9f5d-b19aee9fc0cb.PNG)

<br>
<br>
<br>
Pageant Key Listのウィンドウが出るので、Add Keyで先ほど生成した拡張子が「.ppk」である
  
"秘密鍵"（PuTTY秘密鍵ファイル）を選択し、Addします。
<br>
<br>
次に、GitHubに公開鍵を登録します。
<br>
公開鍵のファイルを何か適当なエディタで開いて中身を確認します。  

例えばGoogle Chromeを開き、
<br>
<br>

![google](https://user-images.githubusercontent.com/29133489/30415642-dd981606-9963-11e7-8351-ab4093f4927f.PNG)
<br>
<br>

以下のように公開鍵のファイルをドラッグすると
<br>
<br>

![dragkan](https://user-images.githubusercontent.com/29133489/30417513-fa01c9b6-996a-11e7-8d45-292c6cde0dc0.png)


<br>
このように中身が確認できます。
<br>
<br>
<br>

![key](https://user-images.githubusercontent.com/29133489/30415671-10580484-9964-11e7-9854-76d6a975a365.PNG)

この公開鍵の中身をすべてコピーします。  

浦田さんが公開鍵をGithubに登録してくださるので、  
浦田さんに公開鍵の登録をお願いするメールを公開鍵のコピーを貼り付けし送ります。  
<br>
<br>
※忘れがちな点  
SourceTreeを使う際は、PCを起動するごとにPageant Key Listから秘密鍵をAddしてください。  
cloneやpushなどの際に使用するため、  
Addしていない状態で行うと警告（error）が出てしまいます。
<br>
<br>
<br>