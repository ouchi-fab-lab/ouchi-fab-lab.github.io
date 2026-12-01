# 読みやすさ部品の導入 進捗（fab-lab）

試作：desk-lab の standing-desk-comparison.md を手本にする。部品の使い方は .claude/agents/article-writer.md「読みやすさの部品」。
新しい事実は足さない。1本ごとに `npm run build` → ⚠️ なしを確認してからここに追記する。

| # | 記事 | 状態 | quickPicks | flow | 備考 |
|---|---|---|---|---|---|
| 1 | home-3d-printer-comparison | 完了 | 3行（A1 mini／CC2 Combo／K2 Pro Combo） | あり（3問・導入直後） | note・warning×2・point×2・details。FAQ Q3 の5文段落を分割。8,314字 |
| 2 | home-laser-cutter-comparison | 完了 | 3行（Falcon A1／M2 20W／Falcon A1C） | あり（3問・導入直後） | 安全の節（保護メガネ・換気・火災・禁止素材）を :::warning で囲む。F1 Lite のクラス表記（公式Class 4／販売ページ クラス1）の併記はそのまま。A4比の計算式を details。5文段落2つを分割。9,929字 |
| 3 | enclosed-3d-printer-comparison | 完了 | 3行（CC2／Kobra S1 Max／Adventurer 5M Pro） | あり（最大3問・導入直後。P2S は商品カードがないため結果のみ・ボタンなし） | 換気・高温部を warning、置き場所リストを check、電気代の式を details。8,083字 |
| 4 | large-3d-printer-comparison | 完了 | 3行（Neptune 4 Max／Kobra S1 Max／K2 Pro Combo） | あり（最大3問・導入直後） | 設置チェックリストを check、重さ・長時間造形を warning、床面積あたり体積と材料費の式を details。5文段落を分割。Kobra 3 Max V2 のノズル温度（300℃／350℃）併記はそのまま。8,002字 |
| 5 | multicolor-3d-printer-comparison | 完了 | 3行（A1 mini Combo／CC2 Combo／P2S Combo） | あり（最大3問・導入直後） | パージの要点を point、原価の式・前提・計算例を details、安全を warning。8,604字 |
| 6 | pla-filament-comparison | 完了 | 3行（SUNLU／Bambu スプール付き／ELEGOO PLA Plus） | あり（2問・導入直後） | 安全上の注意を warning、RFID・1kgの差を point、計算例を details。5文段落2つを分割。8,130字 |
| 7 | resin-3d-printer-comparison | 完了 | 3行（Photon Mono 4／Mars 5 Ultra／Saturn 4 Ultra 16K） | あり（2問・導入直後） | 安全の節（SDS・手袋・換気・IPA・廃液）を warning、そろえるもの表を check、レジン代の式を details。5文段落を分割。Photon Mono 4 の積層厚さ併記はそのまま。8,365字 |
| 8 | 3d-printer-electricity-cost | 完了 | 3行（A1 mini／A1／ELEGOO PLA） | なし（計算型で、選ぶ記事ではないため） | 先に結論・平均消費電力・原価を point、計算例を details、長時間造形を warning、原価のチェックリストを check。5文以上の段落3つを分割。7,408字 |
| 9 | filament-drying-storage | 完了 | 3行（ELEGOO 真空保存セット／SUNLU S1 Plus／Space Pi V2） | あり（2問・「乾燥機・保管用品の選び方」の節。ガイド型だが選ぶ判断がはっきりしているため） | 安全上の注意を warning、電気代の前提を note、計算例を details。5文段落を分割。8,365字 |
| 10 | how-to-start-3d-printing | 完了 | 3行（A1 mini／A1／Photon Mono 4） | あり（2問・FDMと光造形の比較の直後。ガイド型だが方式選びの判断がはっきりしているため） | 安全の節とレジンの注意を warning、購入前チェックリストを check。5文段落2つを分割。7,617字 |

全10本完了（2026-12-01）。commit/push は未実施（社長レビュー待ち）。
