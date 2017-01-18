# Prominence3D for Unity（テスト版）
<br>
## 概要
Prominence3Dで作成した３Ｄゲームエフェクトを、Unityで簡単に表示するためのものです。<br>
まだテスト版で、不具合がたくさんあります。実用はお勧めしません。<br>
![スクリーンショット](http://game-hikidashi.com/wp-content/uploads/2017/01/unity03.png)<br>
<br>
## お願い
ここまで力技で開発したものの、作者はUnityやC#での開発経験が無いため、<br>
実用に耐えうるものを個人で完成させるのは難しいと考えております。<br><br>
そこで、オープンソースとして公開いたします。<br>
自由に改良して使っていただき、プルリクエストしていただけるとありがたいです。<br>
コミッターも募集しています。
<br>
なお、開発に協力していただければProminence3Dのシリアルキーを無償でお譲りすることも可能です。<br>
<br>

## 自作ゲームでの使用方法
### ①エフェクトファイルを用意する
Prominence3Dでエフェクトを作成し、メニューの「ファイル」⇒「バイナリ書き出し」を選択します。<br>
「p3b」ファイルと、使用している素材ファイルが出力されます。<br>
Unityで任意の場所に「Resources」というフォルダを作成し、書き出したファイルをそこに入れます。<br>
![Resourcesフォルダ](http://game-hikidashi.com/wp-content/uploads/2017/01/unity00.png)<br>
※バイナリ書き出しを行うには行うには、Prominence3Dのバージョンが1.7.3以上で、<br>
　シリアルナンバーを購入してアクティベートしてある必要があります。<br><br>
※「*.p3b」ファイルと使用している素材ファイルは、同じ場所に置いてください。<br><br>
※②でダウンロードするデータの中にサンプルがあるので、テスト用にお使いください。<br><br>

### ②サンプルプログラムをダウンロード
[https://github.com/KakeruFujimiya/Prominence3D_for_Unity](https://github.com/KakeruFujimiya/Prominence3D_for_Unity)へ行き、<br>
必要なファイルをダウンロードします。<br>
![ダウンロード](http://game-hikidashi.com/wp-content/uploads/2016/12/ss_download-1.png)<br><br>

### ③ダウンロードしたファイルを取り込む
ダウンロードしたZipファイルを解凍し、その中のAssetsフォルダ内にある<br>
「Prominence3D」フォルダを、自作ゲームのAssetsフォルダにコピーする。<br>
![Prominence3Dフォルダ](http://game-hikidashi.com/wp-content/uploads/2017/01/unity01.png)<br><br>

### ④エンジンの準備
Prominence3Dフォルダの中に「P3DEngine」というプレハブがあるので、それをシーンに配置する。<br>
配置したP3DEngineを選択して、インスペクターで次のように設定する。<br>
* File Directory　⇒　エフェクトファイルを保存した場所<br>
* Effect File　⇒　Sizeに使いたいエフェクトの数、Element0～にエフェクトのファイル名<br><br>
![P3DEngineの設定](http://game-hikidashi.com/wp-content/uploads/2017/01/unity02.png)<br>
それ以外の項目は、基本的にそのままでＯＫです。<br><br>

### ⑤エフェクトの再生
エフェクトを再生したいタイミングで、次のスクリプトを記述します。<br>
`GameObject.Find("P3DEngine").GetComponent<P3DEngine>().Play(0, new Vector3(0, 0, 0), false);`<br>
第１引数は再生したいエフェクトの番号。（④でファイル名を指定したElementの番号）<br>
第２引数はエフェクトを出したい場所。<br>
第３引数はループ再生させるかどうか。<br><br>

## 既知の問題点
* エディタ上でしか表示されない（大問題）
* ３Ｄモデルを使用したエフェクトには未対応。
* 軌跡を使うとテクスチャの向きが反対になる。
* 他のオブジェクトとの前後関係がおかしい。
* 親オブジェクトを回転させたら皆回転してくれるかと思ったらしてくれない。
* エフェクトによって（噴火とか）大量のエラーが出る（問題なく描画はされるが）
* パーティクルの数が増えると遅い（そもそもパーティクルをゲームオブジェクトで表現するのが正しいのか疑問）

