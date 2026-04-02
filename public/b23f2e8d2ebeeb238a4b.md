---
title: PlatformIOでRP2040-Zeroを動かす
tags:
  - Arduino
  - PlatformIO
  - RP2040
  - Shigezone
private: false
updated_at: '2023-12-24T01:09:21+09:00'
id: b23f2e8d2ebeeb238a4b
organization_url_name: null
slide: false
ignorePublish: false
---
最近は値段の安い[Seeeduino XIAO RP2040](https://www.switch-science.com/products/7634)を使うことが多かったのですが、秋葉原ラジオデパートの[Shigezone](https://www.shigezone.com/)さんでさら安価な[RP2040-Zero](https://www.switch-science.com/products/7886)が売っていたので購入してみました。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/f8b2208b-9928-c5c7-eaf9-3ad29d357e17.png)

とりあえず「[PlatformIOでXIAO RP2040を動かす](https://qiita.com/ELIXIR/items/d8724138fc2b069bf1f1)」の記事と同じ設定でビルド＆書き込みできました。
追記：RP2040-Zeroの設定が追加されたので、そちらを使用するとよいかと思います。
```
[env:waveshare_rp2040_zero]
platform = raspberrypi
board = waveshare_rp2040_zero
framework = arduino
```
NEOPIXELおよびピンの番号は違う（というかピン数が多い）ので、[こちら](https://www.switch-science.com/products/7886)を参考にピン番号を変更したところ、LチカおよびNeoPixelで動作を確認できました。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/02558dbc-5bbf-5bd9-7231-86e3c83af0a6.png)

というわけで苦もなく使えそうですので、こちらのマイコンボードも積極的に使っていきたいと思います。
