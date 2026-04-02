---
title: カメラの消失点を移動させる
tags:
  - Unity
  - 3D
private: false
updated_at: '2024-11-16T13:57:36+09:00'
id: 0d9ae0715ffb9b6cacc4
organization_url_name: null
slide: false
ignorePublish: false
---
Unityを使うと、カメラ左右に並べるだけで[簡単にVRコンテンツを作成する](http://qiita.com/ELIXIR/items/084839ae0824985fcfaf)ことができます。

ただ昨今のスマホは大きいので、普通に画面に表示すると左右に並べた画像の中心が目の距離より大きくなり、立体視がしにくくなってしまいます。

そんな時は[カメラの消失点を移動させる](http://docs.unity3d.com/ScriptReference/Camera-projectionMatrix.html)ことで違和感を緩和できます。

*Cameraオブジェクトにアタッチして使用できるよう下記コードを修正しました。*

```c#:VanishingPointCtrl.cs
using UnityEngine;
using System.Collections;

namespace CameraUtils
{
    [HelpURL("http://docs.unity3d.com/ScriptReference/Camera-projectionMatrix.html")]
    [RequireComponent(typeof(Camera)), ExecuteAlways]
    public class VanishingPointCtrl : MonoBehaviour
    {
        [SerializeField, Range(-0.1f, 0.1f)] private float offsetX = 0f;
        [SerializeField, Range(-0.1f, 0.1f)] private float offsetY = 0f;
        Camera m_camera;

        void Start()
        {
            m_camera = gameObject.GetComponent<Camera>();
        }

        void LateUpdate()
        {
            if (m_camera == null)
            {
                m_camera = gameObject.GetComponent<Camera>();
            }
            SetVanishingPoint(new Vector2(offsetX,offsetY), m_camera);
        }

        static public Matrix4x4 PerspectiveOffCenter(float left, float right, float bottom, float top, float near, float far)
        {
            float x = (2f * near) / (right - left);
            float y = (2f * near) / (top - bottom);
            float a = (right + left) / (right - left);
            float b = (top + bottom) / (top - bottom);
            float c = -(far + near) / (far - near);
            float d = -(2f * far * near) / (far - near);
            float e = -1f;
            Matrix4x4 m = new Matrix4x4();
            m[0, 0] = x; m[0, 1] = 0f; m[0, 2] = a; m[0, 3] = 0f;
            m[1, 0] = 0f; m[1, 1] = y; m[1, 2] = b; m[1, 3] = 0f;
            m[2, 0] = 0f; m[2, 1] = 0f; m[2, 2] = c; m[2, 3] = d;
            m[3, 0] = 0f; m[3, 1] = 0f; m[3, 2] = e; m[3, 3] = 0f;
            return m;
        }

        static public void SetVanishingPoint(Vector2 perspectiveOffset, Camera cam)
        {
            cam.ResetProjectionMatrix();
            Matrix4x4 m = cam.projectionMatrix;
            float w = 2f * cam.nearClipPlane / m.m00;
            float h = 2f * cam.nearClipPlane / m.m11;
            float left = -w / 2f - perspectiveOffset.x;
            float right = left + w;
            float bottom = -h / 2f - perspectiveOffset.y;
            float top = bottom + h;
            cam.projectionMatrix = PerspectiveOffCenter(left, right, bottom, top, cam.nearClipPlane, cam.farClipPlane);
        }
    }
}
```

![ss0.png](https://qiita-image-store.s3.amazonaws.com/0/59911/c29414f6-8431-05ba-14c5-ac27ad296668.png)

![ss1.png](https://qiita-image-store.s3.amazonaws.com/0/59911/66dc4763-d3a5-1f34-8ffc-fd8ea9a82075.png)

VR以外でも、「画面全体に３D空間を表示しておきたいけど、右半分にはUIがたくさん表示されるので、消失点を左のほうに寄せたい」といった場合に使用できます。
