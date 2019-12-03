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

Jetson nanoはマイクロUSB端子にPCを接続することで、簡易的なネットワーク接続を行うことができます。PCからは固定アドレス 192.168.55.1 でJetson nanoにアクセスすることができます。

1. 管理者からWi-Fi接続に必要なアクセスポイント名、パスワードを入手する

1. SSHクライアントでJetson nanoに接続し、user ``jetbot`` 、password ``jetbot``でログインする
    ```sh
    $ ssh jetbot@192.168.55.1
    ```

2. nmtuiコマンドを使ってネットワーク接続の設定を行う
    ```sh
    $ sudo nmtui
    ```

    1. Edit a connection を選択
        <img src="images/nmtui-01.png" width="640">

    1. 右側のメニューから``<add>``を選択し、New ConnectionからWi-Fiを選択する
        <img src="images/nmtui-02.png" width="640">

    1. 管理者から与えられた接続情報に従い、以下の項目を入力する
        * Profile name
          * デフォルトのままでかまいません。
        * Device
          * （空白）
        * SSID
          * 管理者から指示されたWi-FiのSSID
        * Mode
            * ``<Client>``
        * Security
          * WPA and WPA2 Personal　を選択
        * Password
          * 管理者から指示されたWi-Fiのパスワード
        <img src="images/nmtui-03.png" width="640">

    1. ``<OK>``、``<Back>``を順に押してメインメニューに戻る

    1. Set system hostname を選択する
        <img src="images/nmtui-04.png" width="640">

    1. Jetson nanoのホストネームを入力する
        * 他の学習者と被らない名前にすること
        * 管理者から指示があればそれに従う
        <img src="images/nmtui-05.png" width="640">

    1. ``<OK>``、``<Quit>``を順に押して設定終了

1. Wi-Fi接続を確認する
    1. 作業用PCがJetson nanoと同じWi-Fiに接続していることを確認する
    1. ホスト名でアクセスできることを確認する
      ```sh
      $ ssh jetbot@(自分で設定したホスト名).local
      ```
      * 少し時間が掛かります。しばらく待っても接続できない場合は設定を見直して下さい。

1. システムをシャットダウンする
    ```sh
    $ sudo shutdown -h now
    ````

これで設定の前半は終了です。ハードウェアのセッティングに戻ってください。ハードウェアのセッティングが完了したら次の作業から再開します。

### Step 4 - ウェブブラウザでJetBotに接続

1. バッテリー横のボタンを押す（電源ON）
2. Jetbotが起動するのを待つ
    > 正常に起動すればOLEDディスプレイにWi-Fi接続のIPアドレスが表示されます。まれに起動に失敗することがあります。
3. ブラウザから ``http://<自分で設定したJetson Nanoのホスト名>.local:8888`` に接続する
    > ホスト名が「algyan-jetbot」だとすると、接続先は ``http://algyan-jetbot.local:8888`` になります。
    > ブラウザはChromeを使うことをお勧めします。Safariでは文字が正常に入手できない現象が起こることを確認しています。
4. Jupiter Notebookのログイン画面がでるので、パスワード ``jetbot`` でログインする

## 次のステップ

 [examples](examples)に進んでください。
