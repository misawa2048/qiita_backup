---
title: アニメーションIKで、（やだ、あの人こっち見てる・・・）にする
tags:
  - Unity
  - Mecanim
private: false
updated_at: '2016-07-15T07:00:57+09:00'
id: 09c3daf0fbcafe1bec99
organization_url_name: null
slide: false
ignorePublish: false
---
Mecanimに対応したキャラクターは、アニメーションに「ある点を見る」という行動をブレンドすることが可能です。

まず、Mecanimに対応したキャラクターを用意します。
![2016-07-12_215738.png](https://qiita-image-store.s3.amazonaws.com/0/59911/37acaced-5e9a-fc0c-1c30-e5e461193125.png)

キャラクターのControllerを選択し、
![2016-07-12_220818.png](https://qiita-image-store.s3.amazonaws.com/0/59911/8d7f45ab-b486-0186-95dd-db9925e42875.png)

AnimatorウインドウでBaseLayerのIK PassをOnにします。
![2016-07-12_215018.png](https://qiita-image-store.s3.amazonaws.com/0/59911/fd1c6463-c7ca-2112-9031-c0e42672caed.png)


用意したキャラクターに、以下のスクリプトをアタッチします。

```csharp:IKLookAt.cs
using UnityEngine;
using System.Collections;

public class IKLookAt : MonoBehaviour
{
    private Animator avator;
    public Transform lookAtObj = null;

    [SerializeField, Range(0, 1)]
    private float lookAtWeight = 1.0f;
    [SerializeField, Range(0, 1)]
    private float bodyWeight = 0.4f;
    [SerializeField, Range(0, 1)]
    private float headWeight = 0.7f;
    [SerializeField, Range(0, 1)]
    private float eyesWeight = 0.5f;
    [SerializeField, Range(0, 1)]
    private float clampWeight = 0.5f;

    // Use this for initialization
    void Start()
    {
        avator = GetComponent<Animator>();
        if (lookAtObj == null)
        {
            lookAtObj = Camera.main.transform;
        }
    }

    void OnAnimatorIK(int layorIndex)
    {
        if (avator)
        {
            avator.SetLookAtWeight(lookAtWeight, bodyWeight, headWeight, eyesWeight, clampWeight);
            avator.SetLookAtPosition(lookAtObj.position);
        }
    }
}
```

（やだ、あの人こっち見てる・・・）
![2016-07-12_215837.png](https://qiita-image-store.s3.amazonaws.com/0/59911/e557dc70-9fb7-2261-f50c-b7f9a5bb6a13.png)

目、首、胴の各ブレンド率、ブレンド制限率などはパラメータで変更可能です。
![2016-07-12_221058.png](https://qiita-image-store.s3.amazonaws.com/0/59911/73fdbab7-0373-dc54-43ad-e1226a063cb3.png)
