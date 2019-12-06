# ALGYAN Jetbot ソフトウェアのセットアップ

ソフトウェアのセットアップ手順について説明します。セットアップは前半と後半に分かれており、前半はJetson nanoを車体シャーシに乗せる前に行います。これは、基本的な設定をできるだけ素の状態のJetson nanoで行うためです。

## Step 1 - JetbotイメージファイルをマイクロSDカードに書き込む

本ハンズオンではJetbotイメージ書き込み済のマイクロSDカードを使います。講師から各グループにつき1枚づつ配布を受けてください。

### Step 2 - Jetson Nanoを起動する

1. マイクロSDカードをJetson Nanoモジュールの下側にあるスロットに挿入する

2. 作業用PCとJetson nanoをUSB A-マイクロUSBケーブルで接続する

3. ショートピンがJetson nanoのJ48端子に挿入されていることを確認する
    * ハードウェアのセッティングをマニュアル通りに行っていれば問題ないはずです。

4. Jetson nanoの電源端子に製品付属の電源ケーブル（片方がUSB-A、反対側がDCプラグ）を接続し、反対側をUSBバッテリーに接続してください。接続が完了したらバッテリー横のボタンを押す（電源ON）

### Step 3 - Jetson nanoの初期設定

> UbuntuベースのLinuxを使ったワンボードマイコンでは、USBタイプの無線LANアダプタを使用した時にパフォーマンスがおおきく損なわれる現象があることが知られています。ここではそれを回避するための設定を行います。

Jetson nanoはマイクロUSB端子にPCを接続することで、簡易的なネットワーク接続を行うことができます。PCからは固定アドレス 192.168.55.1 でJetson nanoにアクセスすることができます。

1. SSHクライアントでJetson nanoに接続し、user ``jetbot`` 、password ``jetbot``でログインする
    ```sh
    $ ssh jetbot@192.168.55.1
    ```

1. 無線LANアダプタの設定を確認する
    ```sh
    $ iwconfig wlan0 | grep Power\ Management
    Power Management:on
    ```

    Power Managementがonになっていることを確認してください。既にoffになっている場合は、この項目の作業を実施する必要はありません。

1. rootユーザになる
    ```sh
    $ sudo su -
    #
    ```

    パスワードの入力を求められることがあります。 `jetbot` と入力してください。

1. cronの設定を行う
    ```sh
    # echo "* * * * * /sbin/iwconfig wlan0 power off" | crontab
    # crontab -l
    * * * * * /sbin/iwconfig wlan0 power off
    # exit
    $
    ```

    Power Managementの設定はシステムによって上書きされることがあるため、1分間隔で更に上書きしてやるという動作を行います。

1. 動作確認

    1分程度待ってから、下記の通りPower Managementの状態を確認します。

    ```sh
    $ iwconfig wlan0 | grep Power\ Management
    Power Management:off
    ```

    Power Managementがoffになっていれば成功です。onのままになっている場合は、更に1分程度待ってからまた試してみてください。それでもonのままの場合は、上記作業のどこかに誤りがあると思われます。もう一度内容を確認しながら作業してください。

これで設定の前半は終了です。ハードウェアのセッティングに戻ってください。ハードウェアのセッティングが完了したら次の作業から再開します。

### Step 4 - ウェブブラウザでJetBotに接続

1. バッテリー横のボタンを押す（電源ON）

2. Jetbotが起動するのを待つ
    * 正常に起動すればOLEDディスプレイにWi-Fi接続のIPアドレスが表示されます。まれに起動に失敗することがあります。
    * `wlan0` のところに表示されているのがJetbotに割り当てられている無線LANのIPv4アドレスです。

3. ブラウザから ``http://<OLEDに表示されているIPv4アドレス>:8888`` に接続する
    > ブラウザはChromeを使うことをお勧めします。Macの場合、Safariを使用すると文字が正常に入手できない現象が起こることを確認しています。

4. Jupiter Notebookのログイン画面がでるので、パスワード ``jetbot`` でログインする

## 次のステップ

 [examples](examples)に進んでください。
