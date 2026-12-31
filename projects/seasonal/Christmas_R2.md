# サンタと雪だるま

サンタは贈り物、雪だるまは星を抱えます。2体は別々に立ちます。

![サンタと雪だるまの造形データからのレンダー](Christmas_R2.jpg)

**幅 × 奥行き × 高さ**　サンタ 53.16 × 49.75 × 75 mm、雪だるま 52.91 × 52.49 × 75 mm

[印刷データ一式をダウンロード](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Christmas_R2.zip) · [設計ソース一式](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) · [作品一覧](README.md)

## 印刷する版を選ぶ

| Bambu Studio プロジェクト | 内容 | 予測時間 | 総使用量 |
|---|---|---:|---:|
| `Christmas_R2_020.3mf` | 標準ペア · 0.20 mm | 23時間08分 | 406.2 g |
| `Christmas_R2_012.3mf` | 精細ペア · 0.12 mm | 38時間57分 | 623.3 g |
| `Santa_R2_020.3mf` | サンタ単体 | 16時間58分 | 297.0 g |
| `Snowman_R2_020.3mf` | 雪だるま単体 | 17時間48分 | 303.5 g |

X1 Carbon、0.4 mmノズル、テクスチャードPEI、Generic PLA、壁2周、充填15%、サポートなし、プライムタワーあり。初層は0.20 mm、通常層は表に特記がなければ0.20 mm。時間と使用量は Bambu Studio 02.08.02.61 での試算で、色替えとタワーを含みます。実機の仕上がりは未確認です。

1. 上の3MFを一つ選び、Bambu Studioで「プロジェクトとして開く」を選びます。
2. フィラメント番号1から4は **白 → 黄 → 赤 → 黒** の順です。実際のAMSの色・素材、ノズル、プレートを照合してください。
3. 使用機に合わせて再スライスし、プレビューで接地、細部、色の境界、フラッシュ量を確認してください。

足元を下に立てて造形します。帽子の縁とひげ、星の先端、マフラーの輪郭を確認してください。2体を別々に刷る場合と比べ、標準ペアは約11時間38分、194.3 gを節約できます。

## 形を編集する

[STL](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Christmas_R2.zip) は共通原点の色別メッシュです。単位はmm。1体分の4ファイルを同時に選び、1オブジェクトの4パーツとして読み込みます。パーツ単位の自動整列・個別接地は避けてください。Santa と Snowman は別のオブジェクトです。各フォルダの4色を一組ずつ読み込みます。

[CAD](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) は形状を作るC++17の設計ソースです。macOSのCommand Line Toolsを用意し、作品別ZIPを展開したフォルダで `sh CAD/build.sh` を実行すると、CAD内の新しいディレクトリにSTLを生成します。配置・配色を引き継いで3MFを組み直す場合は [全10作品の編集用データ](https://github.com/syouya0618/3d-print-workshop/releases/download/seasonal-2026.12/Seasonal_CAD.zip) に含まれる `tools/README.md` を参照してください。

飾り専用です。小さな部品や欠けた破片は乳幼児の手が届かない場所で扱ってください。画像は造形データから描画したものです。

© 2026 [syouya0618 / 3d-print-workshop](https://github.com/syouya0618/3d-print-workshop) · 2026-12-31

自作の設計・造形データは [CERN-OHL-P-2.0](../../LICENSES/CERN-OHL-P-2.0.txt)、ガイドと自作レンダーは [CC BY 4.0](../../LICENSES/CC-BY-4.0.txt) に従います。メーカー由来の機器設定、プリセット、商標は対象外です。
