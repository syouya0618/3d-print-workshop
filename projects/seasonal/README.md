# 迎春とクリスマスの3Dプリント

年越しそばを抱えた午と、鏡餅になった未。小さな干支のペアから、光の透けるツリーまで、飾る場所に合わせて選べます。

**画像か作品名を選ぶと、寸法・印刷条件・その作品のZIPを開けます。**　[現行版の配布ページ](https://github.com/syouya0618/3d-print-workshop/releases/tag/seasonal-2026.12) · [設計ソース一式](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) · [SHA-256](SHA256SUMS.txt)

## 迎春

| [ゆく年、くる年](YukuKuru_R3.md) | [獅子舞「福かじり」](Shishimai_R1.md) | [初日の出まねき](Maneki_R1.md) |
|:---:|:---:|:---:|
| [![午と未](YukuKuru_R3.jpg)](YukuKuru_R3.md) | [![獅子舞](Shishimai_R1.jpg)](Shishimai_R1.md) | [![招き猫](Maneki_R1.jpg)](Maneki_R1.md) |
| 50・75 mmのペアと単体 | 白い唐草と二本の金歯 | 初日の出を刻んだ小判 |
| **[にっこり福だるま](Daruma_R1.md)** | **[福を背負った大黒天](Daikokuten_R1.md)** | **[初夢かがみもち](Kagamimochi_R1.md)** |
| [![福だるま](Daruma_R1.jpg)](Daruma_R1.md) | [![俵に座る大黒天](Daikokuten_R1.jpg)](Daikokuten_R1.md) | [![梅結びの鏡餅](Kagamimochi_R1.jpg)](Kagamimochi_R1.md) |
| 目入れ用も収録 | 梅の小槌と福袋 | 門松とのセットも収録 |
| **[梅むすび門松](Kadomatsu_R1.md)** | **[円窓の初日](Enso_Kadomatsu.md)** | **[暁の富士](Akatsuki.md)** |
| [![一対の門松](Kadomatsu_R1.jpg)](Kadomatsu_R1.md) | [![円窓と雪富士](Enso_Kadomatsu.jpg)](Enso_Kadomatsu.md) | [![横長の富士と初日](Akatsuki.jpg)](Akatsuki.md) |
| 一対は短い竹を内側に | 一体版と差し込み版 · [A4ガイド](Enso_Kadomatsu_A4.pdf) | 幅160 mm · [A4ガイド](Akatsuki_A4.pdf) |

## クリスマス

| [サンタと雪だるま](Christmas_R2.md) | [FDMクリスマスコレクション](Christmas_FDM_16.md) |
|:---:|:---:|
| [![贈り物と星を抱いたペア](Christmas_R2.jpg)](Christmas_R2.md) | [![クリスマスの飾り](Christmas_FDM_16.jpg)](Christmas_FDM_16.md) |
| 高さ75 mmの2体。標準・精細ペアと各単体 | ツリー3種、ランタン、そり、吊り飾り、サンタの全16作品 · [部品表](Christmas_Parts.csv) |

初めての多色印刷には、厚さ3.6 mmの **[F-03 雪結晶](Christmas_FDM_16.md)** が手軽です。水色の本体に白を重ねます。サンタと雪だるまを両方飾るなら、標準ペアでまとめて刷ると単体2回より約11時間38分、約194 gを節約できます。いずれもスライサーでの試算です。

## 設計履歴と試験資料

| [旧版とFusionの履歴](archive/) | [分解図と試験片](engineering/) | [原画と設計指示](concepts/) |
|:---:|:---:|:---:|
| [![サンタと雪だるまの平置き版](archive/Flat.png)](archive/) | [![クリスマスツリーの分解図](engineering/Exploded.png)](engineering/) | [![午と未の原画](concepts/Zodiac.png)](concepts/) |
| 平置き版・初代の干支・ツリーの中間版 | 嵌合試験・別角度・制作時の検査結果 | 原画14枚と造形の指示文 |

旧ツリーには部品同士が干渉する版があります。完成品の印刷には上の作品一覧をお使いください。 [技術資料と旧版のZIP一覧](https://github.com/syouya0618/3d-print-workshop/releases/tag/seasonal-history-2026.12) · [追加分のSHA-256](HISTORY_SHA256SUMS.txt)

## 印刷と編集

- **印刷する**　各作品のZIPに日本語のREADMEを同梱しました。3MFはBambu Studioでプロジェクトとして開き、プリンター・ノズル・材料・色の順番を確認して再スライスしてください。写真の代わりに造形データのレンダーやスライス見本を掲載しています。全作品の実機造形・組立は未検証です。
- **迎春9作品とサンタ・雪だるまを編集する**　[Seasonal_CAD.zip](Seasonal_CAD.zip) を展開し、`seasonal/tools/README.md` を参照してください。C++17の形状定義から64種類の色別STLと28版の3MFを再生成できます。色別STLは共通原点を保ち、1体ずつまとめて読み込みます。
- **FDMコレクションを作る**　[16作品の印刷ガイド](Christmas_FDM_16.md)から、組み立てる分割版か一体型を選びます。主な形式はSTLで、雪結晶には2色の3MFもあります。このZIPにツリーのFusion途中版と参考DXF、サンタ一体型の生成コードと復元した断面表を収録しました。Fusion途中版と配布STLの版の一致は未確認です。

[工房トップ](../../README.md) · [自作設計データのライセンス](../../LICENSES/CERN-OHL-P-2.0.txt) · [ガイド・自作レンダーのライセンス](../../LICENSES/CC-BY-4.0.txt)
