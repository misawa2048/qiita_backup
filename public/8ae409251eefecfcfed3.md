---
title: MacでYolo11をインストールした際のログ
tags:
  - Mac
  - YOLO
  - yolo11
private: false
updated_at: '2025-06-21T19:58:14+09:00'
id: 8ae409251eefecfcfed3
organization_url_name: null
slide: false
ignorePublish: false
---
個人用備忘録です。

```
% pip install --upgrade pip
% python -m venv myenv
% . myenv/bin/activate
(myenv) % cd myenv 
(myenv) myenv % pip install ultralytics
(myenv) myenv % pip uninstall numpy 
(myenv) myenv % pip install "numpy<2.0"
(myenv) myenv % curl -O https://github.com/ultralytics/assets/releases/download/v8.3.0/yolo11n.pt
(myenv) myenv % yolo predict model=yolo11n.pt source='https://ultralytics.com/images/bus.jpg'
  :
(myenv) myenv % deactivate
```
./runs/detect/predict/bus.jpgが生成されていれば成功です。
![bus.jpg](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/d550e5fe-4b54-4126-9d1a-0d46b6e74982.jpeg)

**トラブルシューティング**
* モデル（yolo11n.pt）はダウンロードできているか？
* [ソース画像](https://ultralytics.com/images/bus.jpg)はあるか？
