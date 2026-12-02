# ワールドデータ「Caerwyn島」（正本）

オーバーロード風オリジナル設定の異世界側の舞台。ユーザー提供の地図 **The Isle of Caerwyn** を元にした固定設定で、全セーブ共通とする。

- 地図画像: `assets/caerwyn-map.png`（標語: "Stone. Tide. Memory. / One island, many paths." / "The sea keeps what the land forgets."）
- **正本は本ファイルの拠点・隣接表**。地図は雰囲気と配置の参照用で、地図と本ファイルが食い違う場合は本ファイルを優先する
- 規模: 面積 500 km²、人口 約18,000人
- 政治: **3つの男爵領（Three Baronies）** が島を分けて治める。男爵領の固有名・領主名・家紋はセーブ作成ごとに新規に命名し、セーブに記録する。本ファイルでは地理上の区分（北部・中東部・南部）で呼ぶ
- 技術・社会水準: 中世ファンタジー寄り。港町Lythorを中心に島内交易と近海航路がある

## 拠点一覧（隣接は双方向）

| 拠点 | 位置 | 性格 | 隣接 | メモ |
|---|---|---|---|---|
| Sanctuary of Neris | 西岸・北寄り | 聖域・灯台 | The Crownspine、Ternwick、The Skerries | 西岸の聖域。航路の目印となる灯台を兼ねる。人目につきにくい静かな場所 |
| The Crownspine | 北部中央 | 山脈 | Sanctuary of Neris、Eldenwood、Mistfen | 島の屋根となる雪の山脈。高所からは島の大半を望めるが、人の往来はほぼない |
| Eldenwood | 中央 | 大森林 | The Crownspine、Mistfen、Lythor、Lake Bracken、Greenmere Vale | 島の心臓部（"One Old Heart"）と呼ばれる古い森。奥地は地元民も入らない。本拠の出現位置の第一候補 |
| Mistfen | 北東・内陸 | 湿地 | The Crownspine、Eldenwood、Caer Highwatch、Lythor | 霧の湿原と水路。道を外れると足を取る。隠れるには向くが大規模な移動には向かない |
| Caer Highwatch | 北東半島の先端 | 城 | Mistfen、Highwatch Peninsula | 北部男爵領の中核とみられる城。半島の付け根を押さえる |
| Highwatch Peninsula | 東岸・北寄り | 半島・断崖 | Caer Highwatch、Glass Coast | 断崖の半島。陸路は細く、海からの接近も難しい |
| Lythor | 中東部・海岸 | 港町（島最大） | Eldenwood、Mistfen、Glass Coast、Lake Bracken、Avelin Isle | 島の玄関口。市場、港、フェリーがある。情報と物資の集積地で、人の出入りを監視しやすい |
| Glass Coast | 東岸・Lythor南 | 海岸 | Lythor、Highwatch Peninsula | 名前の由来となる滑らかな岩と砂の海岸。見通しがよい |
| Avelin Isle | 南東沖 | 離島・塔 | Lythor | Lythorからのフェリーでのみ往来する離島。塔が立つ。隔離された場所 |
| Greenmere Vale | 西部・内陸 | 農村地帯 | Ternwick、Eldenwood、Lake Bracken、Myr Bay | 田畑と小さな湖のある穀倉地帯。人口密度は島では高め。食料の供給地 |
| Ternwick | 西岸・南寄り | 村 | Sanctuary of Neris、Greenmere Vale、Myr Bay、The Skerries | 西岸の漁村。島の表玄関であるLythorからは遠く、噂が届くまで時間がかかる |
| The Skerries | 西沖 | 小島群 | Ternwick、Sanctuary of Neris | 小船でのみ往来する岩礁の小島群（地図では "Wyrm's" の文字を伴う）。隠れ家や中継点に向く |
| Lake Bracken | 中央・南寄り | 湖 | Greenmere Vale、Eldenwood、Lythor、Bracken Hills | 島最大の湖。周辺は開けており、隠蔽には向かない |
| Bracken Hills | 湖の南 | 丘陵 | Lake Bracken、Southreach | わらびの丘陵地帯。緩やかな起伏が視線を切る |
| Myr Bay | 南西岸 | 湾 | Ternwick、Greenmere Vale、Southreach | 南西の入り江。浅瀬が多く、大型船は近づけない |
| Southreach | 南部 | 辺境地帯 | Bracken Hills、Myr Bay、Dun Avel | 南部男爵領の領域。北の地域との往来は少なく、独自の空気がある |
| Dun Avel | 南端 | 城・町 | Southreach | 南部男爵領の中核とみられる南端の城町。Lythorからは島を縦断する距離がある |

代表的な経路: Lythor → Eldenwood → Greenmere Vale → Ternwick（3手、島を横断）。Lythor → Lake Bracken → Bracken Hills → Southreach → Dun Avel（4手、島を縦断）。Caer Highwatch → Mistfen → Lythor（2手）。

## 地図と接続の判定

- 移動できるかどうかは、上の隣接表だけで判定する。地図上で近接して見えても、隣接表に無い接続は無いものとする
- 海を介する接続は Avelin Isle（フェリー）と The Skerries（小船）のみ。泳いで渡る、飛んで渡るなどの手段は、PC・配下の能力として明示されている場合に限り、GMがその都度可否と代償を示す
- 距離感: 島は500 km²（概ね20〜25km四方）。隣接1拠点の移動は徒歩で半日〜1日、騎乗・車両・転移手段があれば短縮される。WorldClockの時間経過はこの距離感と矛盾させない

## 勢力の枠組み

固有名・人物名はセーブ作成ごとに新規命名し、セーブの「隣接勢力」に記録する。ここでは枠組みだけを固定する。

- **北部男爵領**: Caer Highwatchを中核とする。半島と山脈に守られ、守りは固いが島内への関心は限定的になりやすい
- **中東部男爵領（またはLythorの自治勢力）**: Lythorの港と市場を握る、島で最も富み、情報に敏感な勢力。本拠の出現に最も早く気づく可能性が高い
- **南部男爵領**: Dun Avelを中核とする。北とは距離があり、反応は遅いが、独自に動きやすい
- **Sanctuary of Neris の守り手**: 政治勢力ではないが、島の古い記憶と航路を握る存在として、噂と予兆の媒介になりうる
- **野盗・密輸などの非公式な動き**: The Skerries、Myr Bay、Mistfen のような人の目の届きにくい場所に根を持ちやすい

## 本拠の出現位置（セーブ作成時に1つ選び、セーブに固定する）

候補と適性:

| 候補 | 適性 |
|---|---|
| Eldenwood 奥地 | 隠蔽は最良。LythorとGreenmere Valeの双方に手を伸ばせる。森そのものに古い何かがいる可能性をフックにできる |
| The Crownspine 山中 | 発見されにくく防衛に有利。ただし島内への展開は毎回山を下ることになる |
| Mistfen | 隠蔽はよいが、本拠の運営（生産・往来）に湿地の代償が常につく |
| The Skerries | 海に守られた隔離本拠。本土への干渉は小船経由になる |
| Bracken Hills | 中央に近く展開は速いが、隠蔽は最も弱く、初期反応が「噂レベル」以上になりやすい |

## 初期反応の段階

本拠の「突然の出現」に対する現地の反応は、以下の段階で管理し、セーブの固定長ステータスに反映する。

`未認識` → `噂レベル` → `警戒` → `敵対`（または `接触済み` から外交関係へ分岐）

出現位置の隠蔽性、配下の活動範囲、発砲・戦闘・目撃の有無で段階が進む。段階を飛ばす場合は、その因果を地の文に組み込む。
