# 組立・嵌合と造形の検証記録

| ツリーの組立位置 | 部品の重なり順 |
|:---:|:---:|
| [![ツリー6本の組立図](Assembly.png)](Assembly.png) | [![ツリー6本の分解図](Exploded.png)](Exploded.png) |

## ツリー・ランタン・サンタ・そり・吊り飾り

[FDM_engineering.zip](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-history-2026.12/FDM_engineering.zip)（5.7 MiB） に初期の組立図・分解図14枚、嵌合試験片と試験仕様をまとめました。各フォルダのREADMEに対象部品・寸法・使用手順があります。

| 展開後の場所 | 確認する箇所 |
|---|---|
| `engineering/Trees/Views` | 螺旋・段重ね・格子の各M/L。Bの段とC-Lの台座を補正する前の形状 |
| `engineering/Trees/Samples` | Aの台座、Bの第1段と第2段、Dの屋根とパネル。試験用8点、比較用5点、計算用1点 |
| `engineering/Fit_tests` | 4組・STL 8点。サンタMのベルトと首、ランタンMのLED座とパネル、そりのランナー、飾りの吊り部 |
| `engineering/Trees/A-M-CAD-only` | CADで削る範囲を示す円筒。印刷対象外 |

**試験片は完成品の交換部品には使えません。** 造形時は[クリスマス16作品のガイド](../Christmas_FDM_16.md)から現行版を選んでください。旧版の一部の計算資料は入力形状が残っていないため、再実行の制限を同梱文書に記載しました。

## 迎春9作品とサンタ・雪だるま R2

[Seasonal_engineering.zip](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-history-2026.12/Seasonal_engineering.zip)（68.0 MiB） に別角度の画像40点、検査記録175点、再描画・計測・再構築のためのソースと設定を収録しました。まず `engineering/Seasonal/README.md` を開き、作業用コピーを作成してください。

これらは制作時のスライスやメッシュの検査記録です。実機の仕上がりや部品の保持力は未確認です。印刷するときは[現行の作品一覧](../README.md)から対象の3MFまたはSTLを選んでください。

[現行の印刷データに戻る](../README.md) · [設計履歴の配布ページ](https://github.com/syouya0618/3d-print-workshop/releases/tag/seasonal-history-2026.12) · [SHA-256](../HISTORY_SHA256SUMS.txt)
