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

実在の街（東京駅・渋谷・新宿・梅田・名古屋・札幌）に上陸した巨大怪獣を、地球防衛隊への**作戦指示**だけで迎え撃つリアルタイム・ストラテジーです。
部隊（戦車・ミサイル車・戦闘機）はAIが自動で戦い、プレイヤーは2Dの作戦マップで「回り込み」「突撃」「ビル陰」「退避」などを指示します。

- 怪獣の背中が光ったら熱線の予兆。赤い帯の中の部隊を逃がし、撃った直後の硬直に畳みかける
- 高層ビルは熱線と戦車の射線をさえぎる。建物は怪獣に踏まれ、熱線で焼かれて崩れる
- 航空爆撃・煙幕・増援の支援は回数限定。個体ごとの条件（重殻・荒天・短気・執念）で使いどころが変わる
- 激昂の薙ぎ払い、最後の抵抗の大熱線を全軍突撃で阻止するクライマックス
- リザルトにランクと「次の一手」のヒント。スマホ縦画面にも対応

テスト用に `?mock`（架空の街で動作）と `?debug`（`window.__kaiju` のテスト用フック）があります。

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
