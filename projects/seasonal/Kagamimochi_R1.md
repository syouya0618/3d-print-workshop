# 初夢かがみもち

眠っている上の餅と、にっこり笑う下の餅。間に梅結びの水引を添えました。

![初夢かがみもちの造形データからのレンダー](Kagamimochi_R1.jpg)

**幅 × 奥行き × 高さ**　鏡もち 63.30 × 58.12 × 75 mm、門松1個 49.18 × 48.14 × 75 mm

[印刷データ一式をダウンロード](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Kagamimochi_R1.zip) · [設計ソース一式](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) · [作品一覧](README.md)

## 印刷する版を選ぶ

| Bambu Studio プロジェクト | 内容 | 予測時間 | 総使用量 |
|---|---|---:|---:|
| `Kagamimochi_R1_75.3mf` | 黄の実 1個 | 13時間29分 | 237.8 g |
| `Kagamimochi_R1_GoldSet.3mf` | 黄の実と黄竹一対 | 24時間08分 | 424.4 g |
| `Kagamimochi_R1_Pine75.3mf` | 赤の実 1個 | 12時間40分 | 229.6 g |
| `Kagamimochi_R1_PineSet.3mf` | 赤の実と緑竹一対 | 26時間38分 | 480.9 g |

X1 Carbon、0.4 mmノズル、テクスチャードPEI、Generic PLA、壁2周、充填15%、サポートなし、プライムタワーあり。初層は0.20 mm、通常層は表に特記がなければ0.20 mm。時間と使用量は Bambu Studio 02.08.02.61 での試算で、色替えとタワーを含みます。実機の仕上がりは未確認です。

1. 上の3MFを一つ選び、Bambu Studioで「プロジェクトとして開く」を選びます。
2. フィラメント番号1から4は **黄の実・黄竹は 白 → 黄 → 赤 → 黒。赤の実・緑竹は 白 → 緑 → 赤 → 黒** の順です。実際のAMSの色・素材、ノズル、プレートを照合してください。
3. 使用機に合わせて再スライスし、プレビューで接地、細部、色の境界、フラッシュ量を確認してください。

セットは鏡もちと左右の門松が独立した3個の飾りです。黄の実と緑竹を組み合わせる場合は、鏡もち単体と緑竹一対を別々に刷ります。

## 形を編集する

[STL](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Kagamimochi_R1.zip) は共通原点の色別メッシュです。単位はmm。1体分の4ファイルを同時に選び、1オブジェクトの4パーツとして読み込みます。パーツ単位の自動整列・個別接地は避けてください。Standard と Pine が鏡もちです。Kadomatsu はセット用に同梱した共通部品です。

[CAD](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) は形状を作るC++17の設計ソースです。macOSのCommand Line Toolsを用意し、作品別ZIPを展開したフォルダで `sh CAD/build.sh` を実行すると、CAD内の新しいディレクトリにSTLを生成します。門松の再生成には別の Kadomatsu_R1 の設計を使います。配置・配色を引き継いで3MFを組み直す場合は [全10作品の編集用データ](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) に含まれる `tools/README.md` を参照してください。

飾り専用です。小さな部品や欠けた破片は乳幼児の手が届かない場所で扱ってください。画像は造形データから描画したものです。

© 2026 [syouya0618 / 3d-print-workshop](https://github.com/syouya0618/3d-print-workshop) · 2026-12-31

自作の設計・造形データは [CERN-OHL-P-2.0](../../LICENSES/CERN-OHL-P-2.0.txt)、ガイドと自作レンダーは [CC BY 4.0](../../LICENSES/CC-BY-4.0.txt) に従います。メーカー由来の機器設定、プリセット、商標は対象外です。
