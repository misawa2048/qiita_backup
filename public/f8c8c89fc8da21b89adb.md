---
title: Unity6プロジェクトはBuilt-inではじめよう（使おうとは言ってない）
tags:
  - URP
  - Built-in
  - Unity6
private: false
updated_at: '2025-01-04T20:05:18+09:00'
id: f8c8c89fc8da21b89adb
organization_url_name: null
slide: false
ignorePublish: false
---
Unity6(6000.26時点)でプロジェクトを新規作成する際、

## Built-inプロジェクトを生成する場合
### Built-in
Built-inでプロジェクトを新規作成すると、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/fa0fdd5b-09a7-39bd-f082-15c207936057.png)

以後もちゃんとBuilt-inを作ってくれます。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/ca99a925-9edd-48c1-056e-cefff8a45867.png)
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/f5ca6a85-c224-6bac-1195-1fc54539d01d.png)

SRPプロジェクトを作成したい場合は Universal RP をインストールすればSRPも作成できます。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/d483c85f-13e0-7605-73ae-05bbb9d44e06.png)

### SRP
SRP(Universal3D)で作ると、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/78782fd6-866b-24bd-cfa9-12798c7d4d2a.png)

NewSceneをBuilt-inで作っても、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/bfadd893-ad3a-3561-7d2f-a14cb56765d0.png)

SRPのシーンが作られます。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/fe49e651-b021-3ff5-8a58-4134c846a7ce.png)
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/0aed8554-df2f-578e-d2fb-67b9930dadda.png)

Built-in用のパッケージは見当たらない(Built-inと言っているんだからあたりまえか…。)
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/b639af04-ec96-62c2-1310-a9d849227a88.png)

ちなみに、いったんUniversal RPをRemoveするとBuilt-in状態になり、再度InstallするとSRPになりますが、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/a3d899d2-7f19-1198-05b2-af82da1d3629.png)
その状態でもBuilt-inは機能しないようです(NewSceneをBuilt-inで作ってもSRPになる)。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/fb3e188d-454a-df95-7445-dbea16a7f79f.png)



## SRP <--> Built-in
### Built-in
Built-inで始めたProjectは、SRPにした後もDefaultRenderPipelineをはがせばBuilt-inになってくれますが、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/0b1f38d6-04e0-453e-e151-84db729cab5f.png)
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/7104c3ec-5b22-8b0a-d75f-207173e28144.png)

### SRP
SRPから始めたプロジェクトはDefaultRenderPipelineをはがしてもBuilt-inになってくれません。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/eef9591f-4999-f876-98ee-7120c5a15f28.png)

## まとめ
自分で何かを作る時はBuilt-inを使うことはあまりないけれど、AssetStoreにある素材やサンプルはまだまだBuilt-inのものも多く、とりあえずサンプルの動きが見たい場合などにマテリアルのコンバートだけでは対応できないものも多いので
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/20c80d68-3589-92cc-2819-424164b094d4.png)

DefaultRenderPipelineをはがせばBuilt-inになってくれる方がありがたいかなと。

以上です。


## 追記
どうやらProject Settings > Quality >Render Pipeline Assetに値が入っているとこちらが優先される（DefaultRenderPipelineが無効になる）ようです。

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1cfdb181-de8a-cb54-c001-de65a62602ff.png)
