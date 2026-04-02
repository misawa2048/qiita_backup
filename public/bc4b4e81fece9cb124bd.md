---
title: Bluetoothスピーカー実験ボードをPlatformIOで動かす
tags:
  - bluetooth
  - PlatformIO
  - ConnectedDoll
  - ADE32CD
  - BitTradeOne
private: false
updated_at: '2022-09-25T20:28:40+09:00'
id: bc4b4e81fece9cb124bd
organization_url_name: null
slide: false
ignorePublish: false
---
BitTradeOneさんより、
[音と光の実験ボード「 Connected Doll」](https://bit-trade-one.co.jp/blog/20220923/)
が発売になりました。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/0d7ad263-88ab-ba14-b3f9-4b21fb46499f.png)
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/453dae1f-5d22-2556-694e-1b7e682a11e4.png)

今回はこれの[サンプルプログラム](https://github.com/bit-trade-one/ADE32CD-Connected-Doll/)をWin/PlatformIOから動かしてみたいと思います。

まずはこちらからサンプルをダウンロードします。
https://github.com/bit-trade-one/ADE32CD-Connected-Doll/
今回はBluetoothスピーカーのチェック用サンプルを動かすだけなので、Git UrlからCloneしてもDownloadZIPでダウンロードしても大丈夫です。

![2022-09-24_200854.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1b53e340-352c-1520-b0ce-abef2a64f5c6.png)

次に空のプロジェクトを作成します。BoardはEspressif ESP32 Dev Moduleを選択します。
![2022-09-24_194619.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/544f768b-2444-606a-d430-f9707fa39590.png)

プロジェクトを作成したら、```main.cpp```を削除し、先ほどBitTradeOneのGitHubよりダウンロードしたフォルダから
```bt_speaker_demo.ino```をsrcフォルダに入れます。
![2022-09-24_194826.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/4ecf85c3-fe5a-dffe-d784-902d037c197b.png)
この状態だとライブラリが不足しており、
```
#include "BluetoothA2DPSink.h"
#include <FastLED.h>
```
のところに波線が入っていると思いますので、これを解決します。

![2022-09-24_195550.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/9f8ce891-2acf-0eb7-4bc3-e737d35c87f5.png)

https://github.com/pschatzmann/ESP32-A2DP

からライブラリをダウンロードし、libの下にドラッグ＆ドロップします。

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/eabd467a-0a12-bca1-fd58-7b89f911baef.png)

次にFastLEDですが、こちらはPlaiformIOのライブラリにあるのでそちらを使用します。
Librariesタブを選択し、検索窓にFastLEDと入力するとライブラリが出てくるので選択します。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1f7f08eb-916c-67ce-132d-c7ab8730c63b.png)

選択したら現在のプロジェクトを選択しインストールします。
![2022-09-24_200107.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/9167d41f-526a-336a-daaa-c34e6f9915c0.png)

これで波線が消えたと思います。
![2022-09-24_200145.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1850b93f-7cd6-fec1-ee43-000902fbb8ce.png)

ビルドの準備が終わったので、実験ボードを接続してビルドをします。エラーが出なければ成功です。
成功するとPCからBT_Musicという名前でBluetoothデバイスを見つけることができるようになるので、これを追加します。

![2022-09-24_200437.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/13f12b10-dafe-68b4-c4a2-28349ec906df.png)

BTO_Musicを選択し、youtubeなどを再生し、音が出ることを確認してください。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/5f2a94c5-2da2-871e-e937-f7429c918f02.png)

おつかれさまでした。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/937f920d-8cf1-ed11-7c3c-07288fd8c649.png)
