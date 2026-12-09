# map3d — 3D地図ビューア

ブラウザで動く3D地図ビューアです。地形・建物を立体表示し、地名検索やクリックでの標高表示ができます。

**公開ページ:** https://particlepudding.github.io/map3d/

## 機能
- 地形の3D表示（強調倍率を調整可）と陰影
- 建物の3D表示（OpenFreeMap）
- ベース地図の切替：標準／地理院地図／航空写真／淡色
- 地名・住所検索（国土地理院 住所検索API）
- クリックで標高表示（国土地理院 標高API）
- 周回カメラ、地球儀表示、名所ジャンプ、現在地、全画面
- PLATEAU 3D都市モデルの表示（都市・詳細度を選択、建物タップで属性表示）
- 表示位置をURLに保存（リンクで視点を共有）

## 怪獣迎撃作戦（ゲーム）
https://particlepudding.github.io/map3d/kaiju/

実在の街（東京駅・渋谷・新宿・梅田・名古屋・札幌）を舞台に、地球防衛隊を指揮して巨大怪獣を迎え撃つターン制ストラテジーの試作です。
建物はOpenStreetMapのデータから読み込み、怪獣が歩くと倒壊します。高いビルは戦車の射線と怪獣の熱線をさえぎります。

## ローカルで動かす
```
python -m http.server 8000
```
で起動し、`http://localhost:8000` を開きます。

## 使用データ・ライブラリ
- [MapLibre GL JS](https://maplibre.org/)
- [OpenFreeMap](https://openfreemap.org/)（© OpenStreetMap contributors）
- [国土地理院タイル・API](https://maps.gsi.go.jp/development/ichiran.html)
- [Mapzen / AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)
- [Project PLATEAU（国土交通省）](https://www.mlit.go.jp/plateau/) 3D都市モデル（データカタログAPI経由の3D Tiles）
- [deck.gl](https://deck.gl/) / [loaders.gl](https://loaders.gl/)
