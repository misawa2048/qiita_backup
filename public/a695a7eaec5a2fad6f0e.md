---
title: UnitV2で遊ぶ
tags:
  - M5stack
  - UnitV2
private: false
updated_at: '2021-05-28T15:18:04+09:00'
id: a695a7eaec5a2fad6f0e
organization_url_name: null
slide: false
ignorePublish: false
---
SwitchScienceさんで購入した[UnitV2](https://www.switch-science.com/catalog/7160/) が届きました！
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/c2f7fc6e-7cf8-b08a-ab88-9c99dcfeff0d.png)

とりあえず動作するところまでの手順です。
１．[ここ](https://docs.m5stack.com/en/quick_start/unitv2/jupyter_notebook)からドライバをダウンロード
２．UnitV2を**付属のUSBTypeCケーブルで**PCに接続
３．デバイスマネージャーを見るとUSB 10/100 LANというのが追加されているので、これを開きドライバの更新＞先ほどダウンロードしたドライバを選択
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/abf4bba5-c2fc-b2e0-33ad-e8d67b2c24a0.png)
４．ネットワークアダプタにSR9900が追加される
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/fd75c49c-cd4b-32c4-91c9-75995fee9111.png)
５．ブラウザから[unitv2.py/](http://unitv2.py/)に接続
６．遊ぶ！

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/c8988bd2-ff9e-a113-a988-3d63caf4e0fd.png)
