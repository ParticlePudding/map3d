# ライセンスとクレジット

## このプロジェクト
map3d（3D地図ビューア）と怪獣迎撃作戦のソースコード、および怪獣「ザグルム」・部隊・演出などのゲーム内の独自要素は **MIT ライセンス** です（[LICENSE](LICENSE)）。
MIT ライセンスが及ぶのはこのリポジトリの著作物だけです。下記の外部ライブラリ・地図データ・フォントは、それぞれのライセンスに従います。
怪獣・兵器・キャラクターはすべてオリジナルで、既存作品とは関係ありません。

## ライブラリ（CDN unpkg.com から読み込み。リポジトリには同梱していません）
| 名前 | 使用箇所 | ライセンス |
|---|---|---|
| [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js) 5.24.1 | 地図表示（両方） | BSD-3-Clause |
| [three.js](https://github.com/mrdoob/three.js) 0.170.0 | 怪獣・部隊・演出（怪獣迎撃作戦） | MIT |
| [deck.gl](https://github.com/visgl/deck.gl) 9.4.2 | PLATEAU 3D Tiles の表示（3D地図ビューア） | MIT |
| [loaders.gl](https://github.com/visgl/loaders.gl) 4.5.5（@loaders.gl/3d-tiles） | 3D Tiles の読み込み（3D地図ビューア） | MIT |

## フォント（Google Fonts から読み込み、怪獣迎撃作戦）
| 名前 | ライセンス |
|---|---|
| [Dela Gothic One](https://fonts.google.com/specimen/Dela+Gothic+One) | SIL Open Font License 1.1 |
| [Noto Sans JP](https://fonts.google.com/noto/specimen/Noto+Sans+JP) | SIL Open Font License 1.1 |

## 地図・地理空間データ
| データ | 使用箇所 | 出典・ライセンス |
|---|---|---|
| 地図タイル・スタイル・建物・道路・線路 | 両方（怪獣迎撃作戦では建物の形と高さ、車・列車が走る道路と線路に使用） | [OpenFreeMap](https://openfreemap.org/)（[OpenMapTiles](https://openmaptiles.org/)）。地図データ © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)（[ODbL](https://opendatacommons.org/licenses/odbl/)） |
| 地理院タイル（標準地図・淡色地図・シームレス空中写真） | 3D地図ビューア（空中写真は怪獣迎撃作戦の地面にも使用） | 出典：[国土地理院](https://maps.gsi.go.jp/development/ichiran.html)（[国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)） |
| 住所検索API・標高API | 3D地図ビューア | 出典：国土地理院 |
| 標高タイル（地形） | 3D地図ビューア | [Mapzen / AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)（元データの出典は[各機関の一覧](https://github.com/tilezen/joerd/blob/master/docs/attribution.md)） |
| 3D都市モデル（建築物） | 3D地図ビューア | 出典：[国土交通省 Project PLATEAU](https://www.mlit.go.jp/plateau/)。著作権は各地方公共団体。[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) ほかのオープンライセンス。データカタログAPI経由の3D Tilesを表示 |

各アプリの地図右下の「ⓘ」から、表示中のデータの出典を確認できます。
