# Googleマップの保存済みが消えていないか確かめる（C123）と、表の小さな無料ツール

![保存した場所 消えてない？](og/lp.png)

Googleマップに保存した場所が、知らないうちに消えていないかを2時点のGoogle Takeoutで比べて確かめます。
保存リストを長く使っている方へ。**データはPCの中だけで比べ、どこにも送りません**。

- 手作業の時: 保存リストを1件ずつスクロールして、前にあった場所を思い出す
- 使った後: 先月と今月のTakeoutを入れると、消えた場所だけが一覧で出る

✔ 追加・消失・変更候補を分けて表示  
✔ PC内だけで動く  
✔ 無料診断（beta）あり  
- 紹介ページ: https://us-account.github.io/c123-wtp-lp/
- 無料で試す（beta）: https://us-account.github.io/c123-wtp-lp/try/

## 表の小さな無料ツール（ブラウザだけで動く・データを送らない）

| ツール | できること |
|---|---|
| [2つの表の不一致チェック](https://us-account.github.io/c123-wtp-lp/csv-diff/) | 2つの表を貼ると、キーの列で突き合わせて違う行・片方にしかない行だけを出します |
| [CSVの文字化け直し](https://us-account.github.io/c123-wtp-lp/csv-fix/) | Excelで開くと文字化けするCSVを、Excelで読めるUTF-8（BOM付き）に変えます |
| [全角半角・空白の統一](https://us-account.github.io/c123-wtp-lp/text-normalize/) | コピーした表の全角と半角、余分な空白をそろえます |
| [請求書の自動作成](https://us-account.github.io/c123-wtp-lp/invoice/) | 取引一覧CSVから、取引先ごとの請求書をまとめて作り印刷・PDF保存できます（インボイス対応） |

新しい無料ツールは [ustoolstudio.com/tools/](https://ustoolstudio.com/tools/?utm_source=github&utm_medium=readme&utm_campaign=c123-wtp-lp) に増やしています。Excel・GASの無料ツールは [office-tools-jp](https://github.com/us-account/office-tools-jp) にもあります。

作成: Us.Tool
