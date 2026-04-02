---
title: '[UE]テクスチャをWEBから読み込む'
tags:
  - UnrealEngine
private: false
updated_at: '2023-08-05T02:27:09+09:00'
id: a1eccd4c92d3e1f09aea
organization_url_name: null
slide: false
ignorePublish: false
---
1.ベースとなるマテリアルを作成し、Param2Dに名前を付けておく
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/fa8d02fa-6785-9ede-38ae-66b4470a4162.png)

2.ブループリントを作成。SetTextureParameterValueに1の名前を入れる
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/a5b7ca40-165c-795e-d82f-48b1eb8fed22.png)

3.1で作成したマテリアルを貼り付けたStaticMeshと2で作成したBPをマップ上に置く
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/b2e908f7-fa81-15c7-fd5b-ffef29ca2557.png)

4.BPのTargetActorにStaticMeshをセット
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/287e7899-5252-faab-fc27-4afcf15797ce.png)

4.実行する
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/ea8fe716-6151-9c94-7ea8-972cb6dc98ed.png)
