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

## 防衛予算の価格の目安（怪獣迎撃作戦）
ゲーム内の装備と弾の値段は、次の公開情報をもとに丸めた目安です（1ドル＝150円で換算）。出動費・ミサイル車とレーザー車の車両価格・機関砲の掃射・煙幕の費用はゲーム用の推定です。
| 項目 | ゲームでの値 | もとにした情報 |
|---|---|---|
| 戦車（10式戦車級） | 1両 15億円 | 単価 約15億円（令和元〜5年度）。Wikipedia「10式戦車」 |
| 戦闘機（F-35A級） | 1機 187億円 | 令和8年度予算でF-35A 8機 1,493億円（[財務省「ファイナンス」2026年5月号](https://www.mof.go.jp/public_relations/finance/202605/202605g.html)） |
| 無人攻撃機（MQ-9A級） | 1機 47億円 | 平均単価 約3,100万ドル（2023年）。Wikipedia「General Atomics MQ-9 Reaper」 |
| 誘導弾（ミサイル車） | 1発 4,000万円 | JAGM 1発 約25〜29万ドル（米陸軍の予算見積の報道） |
| 空対地ミサイル（無人攻撃機） | 1発 2,200万円 | ヘルファイアII 1発 約13〜16万ドル（[The Defense Post](https://thedefensepost.com/2021/03/22/agm-114-hellfire-missile/)） |
| 戦車の徹甲弾 | 1発 150万円 | M829A4 1発 約1万ドル（2014年の初回発注。Wikipedia「M829」） |
| レーザー | 1照射 約2,000円 | 英国 DragonFire は1発10ポンド未満（[英国政府の発表](https://www.gov.uk/government/news/advanced-future-military-laser-achieves-uk-first)）。防衛装備庁も「迎撃にかかるのは電気代のみ」と説明 |
| 徘徊型ドローン（ドローン群） | 1機 1,500万円 | Switchblade 600 は1発 約10万ドルとの報道（[The War Zone](https://www.twz.com/news-features/tank-busting-switchblade-400-joins-aerovironments-family-of-kamikaze-drones)） |
| 航空爆撃 | 1回 1億円 | 誘導爆弾キット 1個 約2.5〜8.4万ドル（[Defense News](https://www.defensenews.com/air/2024/05/28/boeing-wins-75-billion-contract-from-us-air-force-for-guided-bombs/)）＋戦闘機4機の出撃（F-35は1飛行時間 約700万円との試算） |

