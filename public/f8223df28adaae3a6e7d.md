---
title: '[Unity] 動かないオブジェクトの後ろに軌跡を出す'
tags:
  - Unity
private: false
updated_at: '2018-04-27T11:37:01+09:00'
id: f8223df28adaae3a6e7d
organization_url_name: null
slide: false
ignorePublish: false
---
自機が常に原点にいると何かと都合がよい、などの理由で、実は自分が止まっていてまわりが動いている、といった作り方をすることがあります。

![2018-04-27_113233.png](https://qiita-image-store.s3.amazonaws.com/0/59911/ad8567ba-c08f-67ea-a3e4-2e684018fd1b.png)


そんな時、「動いている感」を出すために軌跡を表示したくても、TrailRenderer は自分が動いていないと軌跡を出してくれません。

そこで、LineRendererを使って自分の後ろに軌跡を作ってみます。

まずは軌跡のスタート地点となる空のオブジェクトを用意します。
そこにAdd Component > Effect > LineRendererをアタッチします

![2018-04-27_112139.png](https://qiita-image-store.s3.amazonaws.com/0/59911/b050c538-674a-35e3-d915-be64e4c40ae2.png)

次に以下のスクリプトを同じオブジェクトにアタッチします

```InvTrail.cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class InvTrail : MonoBehaviour {
    [SerializeField] float m_spd=10f;
    [SerializeField] int m_positionCount = 50;
    LineRenderer m_lr;
    Vector3[] m_oldPos;
    int m_cnt;

	// Use this for initialization
	void Start () {
        m_lr = GetComponent<LineRenderer>();
        if (!m_lr)
            Destroy(this);

        m_lr.positionCount = m_positionCount;
        m_oldPos = new Vector3[m_lr.positionCount];
        for (int i = 0; i < m_oldPos.Length; ++i)
        {
            m_oldPos[i] = transform.position;
        }
        m_lr.SetPositions(m_oldPos);
        m_cnt = m_oldPos.Length - 1;
    }
	
	// Update is called once per frame
	void Update () {
        Vector3 wSpd = transform.rotation * Vector3.back * m_spd;
        m_cnt = Mathf.Max(0,m_cnt - 1);
        for (int i = m_oldPos.Length-1; i > m_cnt; --i)
        {
            m_oldPos[i] = m_oldPos[i-1]+wSpd*Time.deltaTime;
        }
        m_oldPos[m_cnt] = transform.position;
        m_lr.SetPositions(m_oldPos);
    }
}
```

実行するとオブジェクトの後ろ方向に軌跡が描画されます

![2018-04-27_112440.png](https://qiita-image-store.s3.amazonaws.com/0/59911/9e1acf2b-a5c2-8c1f-8fee-e06b549cfce2.png)

マテリアルや見かけの移動速度などパラメータを調整します
m_spdは見かけのスピード、m_positionCountは軌跡の頂点数です

![2018-04-27_112839.png](https://qiita-image-store.s3.amazonaws.com/0/59911/6ae734e8-ea53-35b7-101d-cf7f2cc16d12.png)

