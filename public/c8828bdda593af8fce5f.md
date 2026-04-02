---
title: sceneの描画を単一のShaderで置き換える
tags:
  - Unity
  - Shader
private: false
updated_at: '2016-04-11T23:05:52+09:00'
id: c8828bdda593af8fce5f
organization_url_name: null
slide: false
ignorePublish: false
---
オブジェクトが水面に沈んでいくとき、
オブジェクトが水面に接した輪郭に沿って
波紋を広げたいな、と思ったのですが、そうすると
波紋の形状をレンダリングするときはShaderを
切り替える必要がありそうです。
どういったタイミングで切り替えたらいいんだろう、
と調べてみたら、ありました。

```
camera.SetReplacementShader
```

まんま願いをかなえてくれそうです。
とりあえず地面の高さでモデルをカットするようなシェーダーを用意して、

```
Shader "Custom/cutFaceEdge" {
  SubShader {
    Tags {  "RenderType" = "Opaque" "Queue" = "Geometry" }
           :
  } 
}
```

次に波紋用のオブジェクトを映すカメラ（RenderTexture用）内で
camera.SetReplacementShader()を呼びます。

```
	void Start () {
		camera.SetReplacementShader(repShader, "RenderType");
	}
```

第2引数は、もとのオブジェクトのマテリアルで用意したタグを使うようですが、
RenderType等あらかじめ用意されているタグでも良いようです。
その場合、もとのマテリアルが"RenderType" = "Opaque"なら
用意したシェーダーも"RenderType" = "Opaque"にする必要があります。

実行してみたら・・・
![01.gif](https://qiita-image-store.s3.amazonaws.com/0/59911/4e8bb733-5cc4-04e5-e651-7c8e69d44dbe.gif)
うまくいきました！

あとはカメラを水面に垂直にして、レンダリングしたイメージを波紋として使えば
いけるんじゃないかな？と思います。
