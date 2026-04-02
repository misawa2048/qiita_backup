---
title: PlatformIO(VSCode)でMicrosoft謹製のシリアルモニターを使う
tags:
  - SerialMonitor
  - VSCode
  - PlatformIO
private: false
updated_at: '2022-08-03T13:58:48+09:00'
id: 6ca7cee9accceba37216
organization_url_name: null
slide: false
ignorePublish: false
---
ArduinoやESP32系マイコンの開発はもっぱら[PlatformIOでやっているのですが](https://elix.jp/app/tools/qiita_index.html?uuid=ELIXIR&tag=PlatformIO)、
ボーレートの変更やシリアルの入出力チェック等、PlatformIOのターミナルではできない/やりにくいことが多いです。
いままではSerialPortHelperを使っていたのですが、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/a0ba3257-544a-78eb-8f01-502dd0d512ca.png)
最近これが起動に失敗するようになってしまいまして、[Readme](https://github.com/imlinhanchao/vsc-serialport-helper/wiki/How-To-Build-SerialPort-Node-module)をみながら修正を試みていたのですが、ふと見ると
[Serial Monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) というMicrosoft謹製のツールが。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/f1cb7145-e82a-e39b-bfdc-567c09a32c62.png)
ということで早速試してみました。


インストールするとコンソールのところに SERIAL MONITOR というタブが追加されるので、
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/77e80e83-e1db-50b2-1e12-abce8417db31.png)
TERMINALをつなぐ前に、もしくはつないだTERMINALを切断してから
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/c3f73cde-6413-a766-f6af-123b1162aab4.png)
SERIAL MONITORタブを選択し、Start Monitoringを押すとモニターを開始します。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/84e0c934-aeb5-08d8-4183-1b74af91b1c2.png)
PortにはArduino Unoを接続しているのですが、文字化けしちゃっていますね(Windows10)。まあよしとしましょう。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/13608285-9ba1-9282-bdff-146937e51047.png)
こんな感じでモニタリングができます。ボーレートも自由に変えられますし、歯車ボタンを押すとさらに細かい設定も可能です。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/00b36493-e41b-11d0-9bcf-f1a47c30c639.png)
また最下段のテキストボックスに文字列を入力して Send Message ボタンを押すと、文字列をシリアルに送ることが可能です
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/1ceb4ca5-5555-9438-bac1-ef601c37dbe5.png)
今のところ申し分ない使い勝手なので、しばらくSerialPortHelperは放置して、こちらのシリアルモニターを使ってみたいと思います。

