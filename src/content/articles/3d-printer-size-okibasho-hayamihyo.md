---
title: 3Dプリンターのサイズと高さ早見表｜置き場所に要る広さ14機種
slug: 3d-printer-size-okibasho-hayamihyo
description: 本体の高さ×幅×奥行きは、A1 miniが365×347×315mm、A1が430×465×410mm、P2Sが478×392×406mm。動かすときに要る奥行きは約390mm・約695mm・約506mm。家庭用3Dプリンター14機種の寸法をメーカー公式の値で並べ、奥行き45cm・60cmの棚や机、幅60cmのラックに入るかをまとめました。
date: 2026-12-27
updated: 2026-12-27
priceCheckedOn: "2026年12月23日"
category: beginners-guide
type: guide
tags: [3Dプリンター, サイズ, 高さ, 置き場所, A1 mini]
products:
  - name: Bambu Lab A1 mini
    price: ""
    spec: "本体347×315×365mm・5.5kg／動くときの奥行き約390mm／造形180×180×180mm（メーカー公開値）"
    pros: ["14機種で本体の奥行きがいちばん小さい（315mm）", "動くときに要る奥行きを公式Wikiが約390mmと示していて、置けるかを判断しやすい"]
    cons: ["ベッドが前後に動くため、本体の奥行きより広い場所が要る", "造形サイズは18cm角まで", "材料（フィラメント）は別に用意する"]
    affiliate:
      amazon: "B0CRYJBKQQ"
      rakuten: ""
  - name: Bambu Lab A1 mini Combo（AMS lite付き）
    price: ""
    spec: "AMS liteを横に置いたとき幅612×高さ483mm（公式Wikiの図）／動くときの奥行き約390mm／造形180×180×180mm"
    pros: ["4色で作る構成の幅と高さを、公式Wikiの図で確かめられる"]
    cons: ["幅が612mm要るため、幅60cmのラックには入らない", "材料（フィラメント）は色の数だけ要る。付属の有無は販売ページで確認する"]
    affiliate:
      amazon: "B0CRYZWJLG"
      rakuten: ""
  - name: Bambu Lab A1
    price: ""
    spec: "本体465×410×430mm・8.3kg／動くときの奥行き約695mm／造形256×256×256mm（メーカー公開値）"
    pros: ["256mm角の造形サイズで、重さは8.3kg"]
    cons: ["前後の余裕を含めて約695mmの奥行きが要り、奥行き60cmの机や棚には収まらない", "開放型で、ABS・ASAはメーカーが推奨していない", "材料（フィラメント）は別に用意する"]
    affiliate:
      amazon: "B0D17TMWFB"
      rakuten: ""
  - name: ELEGOO Centauri Carbon 2
    price: ""
    spec: "本体398×404×490mm・17.5kg／造形256×256×256mm／密閉型CoreXY（メーカー公開値）。多色ユニットなしの単体"
    pros: ["256mm角の密閉型で、本体の奥行きは404mm", "ベッドが前後に動かない方式（CoreXY）"]
    cons: ["本体17.5kgで、丈夫な台が要る", "背面などに空ける寸法は、確認した公式資料に記載がない", "材料（フィラメント）は別に用意する"]
    affiliate:
      amazon: "B0GYYL7PP8"
      rakuten: ""
chart:
  title: "メーカーの数字で見る、要る奥行き（mm）"
  rows:
    - label: "A1 mini（公式Wiki）"
      value: 390
      display: "約390mm"
      highlight: true
    - label: "P2S（本体406＋後ろ100）"
      value: 506
      display: "506mm"
      highlight: false
    - label: "A1（公式Wiki）"
      value: 695
      display: "約695mm"
      highlight: false
    - label: "Adventurer 5M（本体402＋前後200ずつ）"
      value: 802
      display: "802mm"
      highlight: false
    - label: "Neptune 4 Max（動作時の最大寸法）"
      value: 950
      display: "950mm"
      highlight: false
    - label: "Adventurer 5M Pro（本体400＋前後350ずつ）"
      value: 1100
      display: "1,100mm"
      highlight: false
  caption: "本体の奥行きが40cm前後で近い機種でも、メーカーが求める空間まで入れると差が大きくなります。"
  note: "※足し算は当サイトの計算。ここに載せたのは、メーカーが動作範囲か周りに空ける間隔を示している機種の一部です。"
quickPicks:
  - label: 奥行き45cmの棚や机
    product: 1
    reason: メーカーの数字で収まることを確かめられたのはA1 mini（約390mm）。幅40cm・高さ42cmも見る
  - label: 奥行き60cmで密閉型がいい
    product: 4
    reason: 本体404mm。後ろに10cm空けても収まる（余白は当サイトの仮置き）。高さは54cm以上を目安に
  - label: 奥行き70cm以上で大きめも作る
    product: 3
    reason: 公式Wikiの約695mmが収まる。幅47cmと、上に掛けるスプールの分を見込んだ高さ（当サイトの仮置きで70cm以上）が必要
flow:
  title: 測った寸法から、置ける機種を選ぶ
  start: q1
  nodes:
    q1: { q: "置き場所の奥行き（内側で使える長さ）は？", options: [{ label: "39cm未満", next: r_none }, { label: "39cm以上52cm未満", next: q_multi }, { label: "52cm以上70cm未満", next: q_mid }, { label: "70cm以上", next: q_large }] }
    q_multi: { q: "幅62cm以上・高さ54cm以上があって、4色で作りたい？", yes: r_minic, no: q_mini }
    q_mini: { q: "幅40cm以上・高さ42cm以上はある？", yes: r_mini, no: r_none }
    q_mid: { q: "ABS・ASAも使える密閉型がほしい？", yes: q_enc, no: q_multi }
    q_enc: { q: "幅44cm以上・高さ54cm以上はある？", yes: r_cc2, no: r_noenc }
    q_large: { q: "ABS・ASAも使える密閉型がほしい？", yes: q_enc, no: q_a1 }
    q_a1: { q: "幅47cm以上・高さ70cm以上があって、256mm角まで作りたい？", yes: r_a1, no: q_multi }
    r_none: { label: "この寸法では", result: "今の場所には置けません", text: "この図で案内できる機種はありません。台を広げるか、置き場所を変えてください。" }
    r_noenc: { label: "この寸法では", result: "Centauri Carbon 2は入りません", text: "単体のP2S（幅40cm・高さ53cm以上、ふたを開ける高さは別）を下の表で確かめるか、場所を変えてください。" }
    r_mini: { result: "Bambu Lab A1 mini（単色）", product: 1, text: "動くときの奥行きは約390mm。材料は別に要ります。スプールを含む高さは公式に記載がないので、上に余裕を残してください。" }
    r_minic: { result: "Bambu Lab A1 mini Combo", product: 2, text: "AMS lite込みで幅612×高さ483mm、奥行き約390mm。材料は別に確認してください。" }
    r_cc2: { result: "ELEGOO Centauri Carbon 2（単体・単色）", product: 4, text: "本体398×404×490mm。上ぶたを開ける高さと背面の間隔は公式に記載がないため、置く前に余裕を確かめてください。多色のComboは幅50×高さ74.3cmで、この図の寸法では足りません。" }
    r_a1: { result: "Bambu Lab A1（単色）", product: 3, text: "奥行き約695mm。AMS liteを足すと幅680×高さ620mmになります。材料は別に要ります。高さ430mmは上に掛けるスプールを含みません。" }
  note: "※高さと、メーカーの数字がない幅・奥行きの余白は当サイトの仮置きです（下の計算の考え方を参照）。台の耐荷重と換気は、この図とは別に確かめてください。"
---

**家庭用3Dプリンターを置くには、本体の奥行きだけでなく「動くときに要る広さ」を測る必要があります。** 小さい部類のA1 miniでも奥行きは約390mm、A1は約695mm要ります。**奥行き30cmの棚には、この記事の14機種はどれも置けません**（本体の奥行きがいちばん小さいA1 miniで315mm）。

| 本体 | 高さ | 幅 | 奥行き | 動くときの奥行き |
|---|---|---|---|---|
| Bambu Lab A1 mini | **365mm** | 347mm | 315mm | 約390mm |
| Bambu Lab A1 | **430mm** | 465mm | 410mm | 約695mm |
| Bambu Lab P2S | **478mm** | 392mm | 406mm | 506mm（後ろ10cm込み） |

<!-- QUICKPICKS -->

:::note
当サイトでは実機を測っていません。寸法はメーカー公式の仕様ページ・Wiki・取扱説明書の値（2026年12月23日確認）で、置き場所に入るかの判定は当サイトの計算です。
:::

<!-- FLOW -->

## 14機種のサイズ早見表（高さ・幅・奥行き・重さ）

| 機種 | 高さ | 幅 | 奥行き | 重さ | 造形サイズ |
|---|---|---|---|---|---|
| Bambu Lab A1 mini | 365 | 347 | 315 | 5.5kg | 180角 |
| Bambu Lab A1 | 430 | 465 | 410 | 8.3kg | 256角 |
| Bambu Lab P2S | 478 | 392 | 406 | 14.9kg | 256角 |
| FLASHFORGE Adventurer 5M | 448 | 363 | 402 | 10.8kg | 220角 |
| FLASHFORGE Adventurer 5M Pro | 453 | 380 | 400 | 14.6kg | 220角 |
| FLASHFORGE AD5X | 448 | 363 | 402 | 10.8kg ※4 | 220角 |
| ELEGOO Centauri Carbon 2 | 490 | 398 | 404 | 17.5kg | 256角 |
| Creality Ender-3 V3 Neo ※1 | 471 | 545.4 | 370 | 7.7kg | 220角 |
| Creality SPARKX i7（本体のみ）※2 | 456 | 470 | 423 | 9.12kg | 260×260×255 |
| Creality K2 Pro | 573 | 445 | 477 | 23.7kg | 300角 |
| Creality K2 Plus | 640 | 495 | 515 | 35kg ※3 | 350角 |
| ANYCUBIC Kobra S1 Max | 584 | 502.7 | 483 | 約25.7kg | 350角 |
| ELEGOO Neptune 4 Max | 740 | 658 | 632 | 18.1kg | 420×420×480 |
| ANYCUBIC Kobra 3 Max V2 | 753 | 706 | 640 | 約18kg | 420×420×500 |

単位はmmです。梱包の箱の大きさではなく、本体の寸法です。FLASHFORGEの3機種は、公式が「スプールホルダーを除く」値と明記しています。ほかの機種は、スプール（材料の巻き）を含むかどうかの記載を確認できていないものがあります。

- ※1 公式の製品ページは498×370×471mm、公式WikiのFAQは545.44×369.5×470.5mmです。表は大きいほうの幅にしました。
- ※2 公式ストアは本体だけ470×423×456mm、スプールホルダーを付けると高さ680mm、CFS Lite 付きの Color Combo は876×423×550mmです（[公式ストア](https://store.creality.com/products/sparkx-i7-3d-printer)。サポートページは本体467×423×456mm・9.3kg）。CFS nano が付く Nano Combo の寸法は確認できていません。
- ※4 日本の[販売ページ](https://apple-tree.co.jp/brand/flashforge/ad5x/)は10.8kg、日本語の[取扱説明書](https://after-support.flashforge.jp/uploads/manual/AD5X.pdf)は11.4kgです。
- ※3 K2 Plusは、公式ページによって32kgの表記もあります。

### 多色ユニットを付けると、幅と高さが変わる

| 構成 | 幅 | 奥行き | 高さ | この寸法の条件 |
|---|---|---|---|---|
| A1 mini＋AMS lite | 612 | 約390（動作時） | 483 | 公式Wikiの図。AMS liteは横置き、高さはチューブ込み |
| A1＋AMS lite | 680 | 約695（動作時） | 620 | 同上 |
| P2S＋AMS 2 Pro | 392 | 406（本体） | 704以上 | AMS（372×280×226mm）を上に置くと仮定した当サイトの足し算。合計の公式値はない |
| Centauri Carbon 2 Combo | 500 | 480 | 743 | 公式の「Machine Size」 |
| K2 Pro Combo | 445 | 505 | 850 | 公式ストアの表記 |
| K2 Plus Combo | 495 | 515 | 916 | 公式の製品ページ |

AD5Xは4色の仕組みが本体に組み込まれた機種ですが、表の寸法はスプールホルダーを除く値で、4色分のスプールを並べた状態の幅は公式に記載を確認できていません。A1の上にAMS liteを載せる置き方もあり、公式Wikiは高さを約80cmとしています。Kobra S1 Max・Kobra 3 Max V2で多色にするACE 2 Pro（368×291.5×236.5mm）は別の箱なので、置く場所が別に要ります。

## 奥行き45cm・60cmの棚や机、幅60cmのラックに入るか

### 計算の考え方

- **メーカーが動作範囲や空ける間隔を示している機種**は、その値を「要る広さ」にします。
  - A1 mini：幅358mm・奥行き約390mm（公式Wikiの図）
  - A1：幅465mm・奥行き約695mm（本体410＋手前90＋後ろ195mm）
  - P2S：左右4mm以上・後ろ10cm以上（公式WikiのFAQの表記）→幅400mm・奥行き506mm
  - Adventurer 5M・AD5X：前後左右に20cm以上（取扱説明書）→幅763mm・奥行き802mm
  - Adventurer 5M Pro：前後左右に35cm以上（取扱説明書）→幅1,080mm・奥行き1,100mm
  - Neptune 4 Max：動作時の最大寸法658×950×960mm（ラックとトレーを含む）
- **示していない機種**は、当サイトの仮置きで、幅は本体＋40mm（左右20mmずつ）、奥行きは本体＋100mm（電源や配線の分）にします。メーカーの基準ではありません。
- **高さ**は、表の本体（多色ユニット込みの構成はその値）＋50mmの仮置きです。**上ぶたや多色ユニットのふたを開ける高さは含みません。**
- **ラック**は「幅60cm」と書かれていても、支柱で内側が狭くなることがあります。ここでは内側の幅を550mmと仮定しました。必ず実物か製品の図で内寸を測ってください。

○＝入る／△＝本体は入るが、当サイトの仮置きの余白が足りないか、動く範囲が分からない／×＝本体か、メーカーが示す広さが入らない

| 機種・構成 | 要る高さ | 奥行き45cm | 奥行き60cm | 幅60cmのラック（内側550mm） |
|---|---|---|---|---|
| A1 mini | 415 | ○ | ○ | ○ |
| A1 mini＋AMS lite | 533 | ○ | ○ | × |
| A1（外付けスプール込み・当サイトの仮置き） | 700 | × | × | ○ |
| A1＋AMS lite | 670 | × | × | × |
| P2S | 528 | × | ○ | ○ |
| P2S＋AMS 2 Pro | 754 | × | ○ | ○ |
| Adventurer 5M／AD5X | 498 | × | × | × |
| Adventurer 5M Pro | 503 | × | × | × |
| Centauri Carbon 2 | 540 | △ | ○ | ○ |
| Centauri Carbon 2 Combo | 793 | × | ○ | ○ |
| Ender-3 V3 Neo | 521 | △ | △ | △ |
| SPARKX i7（単色・スプールホルダー込み） | 730 | △ | △ | ○ |
| K2 Pro | 623 | × | ○ | ○ |
| K2 Pro Combo | 900 | × | △ | ○ |
| K2 Plus | 690 | × | △ | ○ |
| K2 Plus Combo | 966 | × | △ | ○ |
| Kobra S1 Max | 634 | × | ○ | ○ |
| Neptune 4 Max | 1,010（動作時960＋50） | × | × | × |
| Kobra 3 Max V2 | 803 | × | × | × |

A1の外付けスプールは、上の横棒に付けます（[公式WikiのFAQ](https://wiki.bambulab.com/en/a1/manual/faq)）。430mmに直径約20cmのスプールの分が加わります。合計の公式値はありません。SPARKX i7 は、公式ストアのスプールホルダー込みの高さ680mmに50mmを足しました。

高さと奥行き・幅は、**3つとも**満たす必要があります。ラックの列は幅だけの判定なので、そのラックの奥行きの列と棚板の間隔も合わせて見てください。

たとえば「奥行き45cmのメタルラックに棚板の間隔50cm」なら、候補は単色のA1 mini（高さ415mm）です。A1 mini＋AMS lite（533mm）は高さが足りません。

<!-- FIGURE -->

## 置くときの注意：台・揺れ・換気・熱・そばを離れない

:::warning メーカーと研究機関の注意
- **台と揺れ**：清潔で安定した平らな作業台に置く（[A1 miniの安全ガイド](https://csm.bblcdn.com/hub/efded0e6114842a485d1bd660e6c4f99.pdf)、[P2Sの安全ガイド](https://csm.bblcdn.com/hub/c32b91204f0b45488c0b2036f8794792.pdf)）。振動が大きい場所や不安定な場所に置かない（[Centauri Carbon 2 Comboの説明書](https://elegoo-downloads.oss-us-west-1.aliyuncs.com/tutorials/Centauri%20Carbon%202%20Combo/Centauri%20Carbon%202%20Combo%20User%20Manual-English-V3.0.pdf)）
- **換気**：換気のよい場所で使う（上の2つのBambu Labのガイド、[Adventurer 5Mの説明書](https://after-support.flashforge.jp/uploads/manual/Adventurer5M.pdf)）
- **熱と火**：熱源や燃えやすい物の近くに置かない（[K2 Plusの説明書](https://wiki.creality.com/en/k2-flagship-series/k2-plus/user-manual)）。動作中と直後のノズル・ベッドに触らない
- **電源**：P2S と A1 mini の安全ガイドは、延長コードやテーブルタップを重ねて使わないよう求めています（[P2S](https://csm.bblcdn.com/hub/c32b91204f0b45488c0b2036f8794792.pdf)・[A1 mini](https://csm.bblcdn.com/hub/efded0e6114842a485d1bd660e6c4f99.pdf)）
- **子ども**：扱いは機種で違う。P2Sは子どもの使用を認めず手の届かない場所に、A1 miniは大人の付き添いを求めている。Centauri Carbon 2 Comboの説明書は、子どもがいそうな場所には適さないとしている。FLASHFORGE の Adventurer 5M・AD5X の説明書は、子どもだけで運転しないよう求めています。
- **動作中に無人にしない**：UL（米国の安全研究機関）の関連組織がまとめた[大学向けの3Dプリンター安全指針](https://chemicalinsights.ul.org/wp-content/uploads/2023/05/UL-200B_1.pdf)は、火災の危険があるため無人で動かさないよう示しています。家庭向けの文書でも機種の説明書でもありませんが、当サイトも、就寝中や外出中は動かさないことをおすすめします。お使いの機種の説明書の指示を優先してください
:::

**押し入れ・クローゼット・扉つきの棚は、寸法が入っても向いているとは限りません。** 換気の条件を満たしにくく、熱もこもります。使用できる室温は機種で違い、安全ガイドや説明書では、A1 miniが15〜30℃、P2Sが10〜30℃、Adventurer 5Mが15〜30℃です。冬の冷えた部屋や夏の締め切った部屋は範囲を外れることがあります。

臭い・微粒子・火災警報器まで含めた確認は、[3Dプリンターの置き場所のチェックリスト](/articles/3d-printer-placement-checklist/)にまとめています。

## 本体のほかに場所が要る物

- **材料（フィラメント）**：本体とは別に要ります。予備のスプールの置き場所と、湿気対策の[乾燥・保管の道具](/articles/filament-drying-storage/)の場所も考えます。
- **多色ユニット**：上の表のとおり、幅か高さが増えます。
- **手を入れる空間**：造形物の取り出し、扉やふたの開け閉め、背面の排出口の掃除の分です。開けたときの寸法は、ほとんどの機種で公表されていません。
- **台の重さの余裕**：本体の重さ＋材料＋道具を、棚板の耐荷重の表示と比べます。K2 Plusは本体だけで35kgあります。

## 機種ごとのくわしい記事

| 機種 | 記事 |
|---|---|
| A1 mini・A1 | [A1 miniとA1の違い](/articles/bambu-a1-mini-vs-a1/) |
| P2S | [P2S ComboとA1の違い](/articles/bambu-lab-p2s-combo-vs-a1/) |
| Centauri Carbon 2 | [Centauri Carbon 2 Comboの解説](/articles/elegoo-centauri-carbon-2-combo-guide/) |
| K2 Pro・K2 Plus | [K2 ProとK2 Plusの違い](/articles/creality-k2-pro-combo-vs-k2-plus-combo/) |
| Ender-3 V3 Neo・SPARKX i7 | [5万円以下の初心者向け比較](/articles/beginner-3d-printer-under-50000/) |
| Adventurer 5M Pro・Kobra S1 Max | [密閉型の比較](/articles/enclosed-3d-printer-comparison/) |
| Neptune 4 Max・Kobra 3 Max V2 | [大型機の比較](/articles/large-3d-printer-comparison/) |
| AD5X・多色ユニット | [多色印刷できる機種の比較](/articles/multicolor-3d-printer-comparison/) |

性能や価格から選びたい場合は[家庭用3Dプリンターのおすすめ比較](/articles/home-3d-printer-comparison/)へどうぞ。

<!-- AD -->

## カードで紹介する機種

上の図で行き先になる4つの構成です。価格はこの記事では扱いません。販売ページの型番と構成（単体かComboか）を確かめてください。

<!-- PRODUCTS -->

## よくある質問（FAQ）

### Q1. A1 miniの高さは何cmですか？

A. 本体は36.5cmです（幅34.7×奥行き31.5cm、公式の仕様）。AMS liteを横に置く構成では、チューブを含めて48.3cmになります（公式Wikiの図）。単体で外付けのスプールを付けた状態の高さは、公式に記載を確認できていません。

### Q2. 奥行き45cmの机に置けるのはどれですか？

A. メーカーの数字で収まると確かめられたのは、A1 mini（約390mm）です。Ender-3 V3 NeoとSPARKX i7は本体の奥行きが45cm未満ですが、動くときに要る広さを確認できていないため△にしました。

### Q3. 幅60cmのスチールラックに置けますか？

A. 内側の幅しだいです。内側550mmと仮定すると、A1 mini、A1、P2S、Centauri Carbon 2などは幅の条件を満たします。A1 mini＋AMS lite（612mm）は入りません。棚板の耐荷重と揺れも確かめてください。

### Q4. ふたを開ける高さはどれくらい必要ですか？

A. この記事で確認した公式資料では、開けたときの合計の高さを確認できませんでした。表の高さに加えて、上が開く機種はふたを持ち上げる・外す空間を残してください。

## まとめ

- 奥行き30cmには置けない。45cmなら、確かめられた候補はA1 mini（約390mm）
- A1は本体410mmでも、動かすには約695mm要る
- 奥行き60cmなら、P2S、Centauri Carbon 2、K2 Pro、Kobra S1 Maxが候補。高さと幅も測る
- Adventurer 5M・5M Pro・AD5Xは、説明書が周りに20〜35cmの間隔を求めている
- 多色ユニットで幅や高さが大きく変わる
- 寸法が入っても、換気・台・そばを離れないことは別に確かめる

### 出典（2026年12月23日確認）

- Bambu Lab：[A1 mini仕様](https://bambulab.com/en/a1-mini/tech-specs)、[A1仕様](https://bambulab.com/en/a1/tech-specs)、[P2S仕様](https://bambulab.com/en/p2s/specs)、[A1 mini FAQ](https://wiki.bambulab.com/en/a1-mini/manual/faq)、[A1 FAQ](https://wiki.bambulab.com/en/a1/manual/faq)、[P2S FAQ](https://wiki.bambulab.com/en/p2s/manual/p2s-faq)、[AMS 2 Pro](https://jp.store.bambulab.com/products/ams-2-pro)
- FLASHFORGE（日本）：[Adventurer 5M](https://flashforge.jp/product/adventurer5m/)、[5M Pro](https://flashforge.jp/product/adventurer5m-pro/)、[AD5X](https://apple-tree.co.jp/brand/flashforge/ad5x/)、[取扱説明書](https://after-support.flashforge.jp/manual/)
- ELEGOO：[Centauriシリーズの仕様比較表](https://wiki.elegoo.com/cc2c/elegoo_centauri_spec_comparison_tabs.xlsx)、[Neptune 4 Max](https://us.elegoo.com/products/neptune-4-max-fdm-3d-printer)
- Creality：[K2シリーズ](https://www.creality.com/products/k2-series)、[K2 Pro Combo（ストア）](https://store.creality.com/products/k2-pro-combo-3d-printer)、[K2 Plus Combo](https://www.creality.com/products/creality-k2-plus-cfs-combo)、[Ender-3 V3 Neo](https://www.creality.com/products/ender-3-v3-neo)、[同FAQ](https://wiki.creality.com/en/ender-series/ender-3-v3-neo/FAQ)、[SPARKX i7（ストア）](https://store.creality.com/products/sparkx-i7-3d-printer)
- ANYCUBIC：[Kobra S1 Max](https://store.anycubic.com/products/kobra-s1-max-combo)、[Kobra 3 Max V2](https://store.anycubic.com/products/kobra-3-max-combo)
