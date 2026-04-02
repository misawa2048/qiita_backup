---
title: '[Unity] アニメーションのブレンド'
tags:
  - animation
  - Unity
private: false
updated_at: '2019-08-21T18:37:37+09:00'
id: 9bb5c5ae3ea52be4c0b7
organization_url_name: null
slide: false
ignorePublish: false
---
アニメーションを同じステート内でブレンドしながら変更する方法です。
複数のアニメーション間を0-1の数値で表現できるのでいろいろと便利です。

![_gif_animation_001.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/2f6a3821-f4cf-bb46-36de-63a9b00f945e.gif)

まずは新しいステートを作ります。ここではRun_endとしました。
![2019-08-21_175030.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/79a4d451-9e50-97f3-b9f0-6a483a54e147.png)

作成したステートを右クリック->Create BlendTree in State を選択します
![2019-08-21_180315.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1f6d6f4e-4b3c-b51a-a56c-5ffe376e871e.jpeg)

するとMotionのところがBlend Tree になるので、これをダブルクリック
![2019-08-21_180633.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/7447e041-6e69-e76d-ce28-2f471c9104da.jpeg)

＋ボタン-Add Motion Field を押してモーションを追加します
![2019-08-21_180814.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/84bcfc60-cebc-4e32-efae-423ba7fe0a51.jpeg)

モーションを追加すると自動的にブレンドパラメーターを設定してくれます。
![2019-08-21_181435.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/87f40bdc-660d-ee51-52ab-4743e4c0a3d2.gif)


アニメーションのブレンドは"Blend"というパラメータを変更することで行います。

```
animator.SetFloat("Blend", [0f-1f]);
```

アニメーションのあるオブジェクトに下記を張り付けて
moveSpeedスライダーバーを動かすとモーションが滑らかにブレンドします。


```AnimationBrendTreeTest.cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AnimationBrendTreeTest : MonoBehaviour
{
    [SerializeField,Range(0,1)] float m_moveSpeed=0f;
    Animator m_animator;

    // Start is called before the first frame update
    void Start()
    {
        m_animator = GetComponent<Animator>();
    }

    // Update is called once per frame
    void Update()
    {
        m_animator.SetFloat("Blend", m_moveSpeed);
    }
}
```
2つ以上のモーションブレンドも可能です
![2019-08-21_183148.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/6405c000-3dd9-23ef-0315-57f5a814b9dc.jpeg)

![gif_animation_004.gif](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/d3cd52e9-d7a1-d257-a15e-1f638b6251a0.gif)

