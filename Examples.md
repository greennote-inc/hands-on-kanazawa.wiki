# 実際に試してみる

ここからはJetbotの動作を実際に試してみます。

> [ソフトウェアのセットアップ](software-setup)を確実に完了しておいてください。

### Example 1 - 基本動作

ウェブブラウザ経由でJetbotをコントロールします。

<a href="images/JL01_Basic-Motion.png"><img src="images/JL01_Basic-Motion.png" height="320"></a>

1. ウェブブラウザから ``http://<OLEDに表示されているIPv4アドレス>:8888`` に接続する
2. デフォルトのパスワード ``jetbot`` でログインする
3. ``~/Notebooks/basic_motion/`` に移動
4. [``basic_motion.ipynb``](../../jetbot/blob/master/notebooks/basic_motion/basic_motion.ipynb) ノートブックを開き、指示に従って操作する
    > Jetbotが実際に動きます。十分なスペースを確保してください。

### Example 2 - 衝突回避

<a href="images/JL03c_Live-demo.png"><img src="images/JL03c_Live-demo.png" height="320"></a>

1. Jetbotをバッテリーに接続し、起動する
2. ウェブブラウザから ``http://<OLEDに表示されているIPv4アドレス>:8888`` に接続する
3. デフォルトのパスワード ``jetbot`` でログインする
4. メニューから ``Kernel`` -> ``Shutdown All Kernels...`` を選択し、動作中のカーネルを全て終了する
5. ``~/Notebooks/collision_avoidance`` に移動する
6. ``live_demo.ipynb`` ノートブックを開き、指示に従って操作する
    > Jetbotの周辺に十分な動作スペースを確保し、慎重に作業を進めてください。

### 終了

引き続き、講師の指示に従って機械学習用データの収集に移ってください。