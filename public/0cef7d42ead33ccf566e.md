---
title: Mapbox GL JS 円をつなぐ線を得る
tags:
  - JavaScript
  - ネタ
  - mapbox
  - Turf.js
  - mapbox-gl-js
private: false
updated_at: '2022-10-03T12:30:52+09:00'
id: 0cef7d42ead33ccf566e
organization_url_name: null
slide: false
ignorePublish: false
---
とあるハッカソンで、台風の進路を投票で決めるというジョークアプリを作成しました。
![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/59911/5d0ac42a-80be-5b58-f554-41119b2ea679.png)
[動画](https://youtu.be/Ex_dubH1Myo)

アプリ製作にはmapboxを用い、補助として[Turf.js](https://turfjs.org/)を使用しました。
Turf.js、めちゃめちゃ便利でmapboxでの開発速度が爆上がりしたのですが、
さすがに「円のリストをつなぐ線を引く」といった関数まではなかったので用意しました。
Turf.jsを利用しているのでとても簡単に実装できています。

```
// get 2vertices line array from circle array
// in:[{coord:[lng,lat],radius:r},{coord:[lng,lat],radius:r},{},...]
// out [lineStringGeojson,lineStringGeojson,...]
getEmvelopeLineArrayFromCirclleArray = function(_circleArray){
    var outArr=[];
    if(_circleArray.length > 1){
        for(var i=0;i<_circleArray.length-1;++i){
            // １番目の円の中心
            var pt0 = turf.point(_circleArray[i+0].coord);
            // ２番目の円の中心
            var pt1 = turf.point(_circleArray[i+1].coord);
            // 直線pt0-pt1の角度
            var ang = turf.rhumbBearing(pt0,pt1, {units: 'kilometers'});
            var pos0a = turf.rhumbDestination(pt0,_circleArray[i+0].radius,ang-90, {units: 'kilometers'}); // pt0から、直線pt0-pt1に垂直で、距離が１番目の円の半径である場所
            var pos0b = turf.rhumbDestination(pt0,_circleArray[i+0].radius,ang+90, {units: 'kilometers'}); // pt0から、直線pt0-pt1に垂直で、距離が１番目の円の半径である場所(反対側)
            var pos1a = turf.rhumbDestination(pt1,_circleArray[i+1].radius,ang-90, {units: 'kilometers'}); // pt0から、直線pt0-pt1に垂直で、距離が２番目の円の半径である場所
            var pos1b = turf.rhumbDestination(pt1,_circleArray[i+1].radius,ang+90, {units: 'kilometers'}); // pt0から、直線pt0-pt1に垂直で、距離が２番目の円の半径である場所(反対側)
            outArr.push(turf.lineString([pos0a.geometry.coordinates,pos1a.geometry.coordinates])); // 直線geojsonを作成してpush
            outArr.push(turf.lineString([pos0b.geometry.coordinates,pos1b.geometry.coordinates]));
        }
    }
    return outArr;
}
```
円のリストを渡すと頂点数２のLineリストが返ってくるので、
```
var LineArr = getEmvelopeLineArrayFromCirclleArray(tmpCircleArr);
if (!map.getSource('multiLineEmvSrc')){
    map.addSource('multiLineEmvSrc', {
        'type': 'geojson',
        'data': {'type': 'FeatureCollection', 'features': LineArr}
    });
}
if (!map.getLayer('multiLineEmv')){
    map.addLayer({
        'id':'multiLineEmv',
        'type':'line',
        'source':'multiLineEmvSrc',
        'layout': {},
        'paint': {
            'line-color': '#fff',
            'line-width': 1,
            'line-opacity': 0.5
        }
    });
}
```
のようにaddSource()/addLayer()してあげると円を結ぶ線を引いてくれます。
