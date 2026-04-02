---
title: '[mapbox]フィルタリングしたレイヤーをクラスター化した結果が０になるのを防ぐ'
tags:
  - JavaScript
  - mapbox
  - mapbox-gl-js
private: false
updated_at: '2022-12-20T01:27:04+09:00'
id: 8e2577db065dbbafff6e
organization_url_name: null
slide: false
ignorePublish: false
---
具体的には下記のような症状を防ぐ方法です。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/2d852a28-9293-cbce-5f03-77f79d8046bf.png)![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/ba4419df-418f-d315-a6f0-35b9b342d700.png)
動画だとわかりやすいのですが、レイヤーのフィルタリングでポイントが表示されていないにもかかわらず、クラスター化すると顕在化し'0'と表示されます。
https://youtu.be/XAmTpVcJfCQ

今回使用させてもらったのは[国土数値情報の医療機関データ](https://nlftp.mlit.go.jp/ksj/gml/datalist/KsjTmplt-P04-v3_0.html)です。
全国の医療機関一覧が位置情報とともに取得でき、かつ[医療機関分類コード](https://nlftp.mlit.go.jp/ksj/gml/codelist/MedClassCd.html)によって区分けされています。これを扱いやすい形にしてmapboxにて表示しました。

レイヤーのフィルタリング方法としては、まず
```
getFilterExpressionPart = function(_ckFlags){
    var tmpEpr = ['any'];
    if((_ckFlags&1)==1){ tmpEpr.push(['==',1,['get','code']]); } // P04_001
    if((_ckFlags&2)==2){ tmpEpr.push(['==',2,['get','code']]); }
    if((_ckFlags&4)==4){ tmpEpr.push(['==',3,['get','code']]); }
    return tmpEpr;
}
```
のような関数で表示する分類に応じたフィルターを作成し、

```
       map.addLayer({
            id: 'hospital-point',
            type: 'circle',
            source: 'hospitalSrc',
            filter: ['all',['!', ['has', 'point_count']],epr],
             :
```
で表示するようにしています。

クラスターレイヤーの設定には
```
        map.addSource('hospitalSrc', {
            'type': 'geojson',
            'data':hospitalAll,
            cluster: true,
            clusterMaxZoom: 10, // Max zoom to cluster points on
            clusterRadius: 20, // Radius of each cluster when clustering points (defaults to 50)
            clusterMinPoints:2,
            clusterProperties: {
                'sump': ['+', ['case', epr, 1,0 ]], //
            }
        });
```
のようにsumpを作成しこれを使用しました。

その結果が上記になるのですが、結論としては

```
        map.addSource('hospitalSrc', {
            'type': 'geojson',
            'data':hospitalAll,
            filter: epr,
            cluster: true,
            clusterMaxZoom: 10, // Max zoom to cluster points on
            clusterRadius: 20, // Radius of each cluster when clustering points (defaults to 50)
            clusterMinPoints:2,
            clusterProperties: {
                'sump': ['+', ['case', epr, 1,0 ]], //
            }
        });
```

のように、sourceに```filter: epr``` を追加することで回避することができました。
sourceにもfilter使えたんですね。。勉強になりました。

https://youtu.be/sxGf27RPoVc
