# プラグイン: MS Spectrum Simulation Neo

**MS Spectrum Simulation Neo** は、MoleditPy の分子構造から電子イオン化質量分析（EI-MS）におけるフラグメンテーションパターンおよび同位体ピーク分布を予測・シミュレーションし、ガウス関数による線幅ブロードニングを適用したインタラクティブな質量スペクトルを描画する解析プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/MS_Spectrum_Simulation_Neo`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Analysis ▸ MS Spectrum Neo` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, NumPy, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 質量分析シミュレーションの特長

- **分子イオンと同位体ピークパターン**: 単同位体質量（Exact Mass）を精密算出し、天然同位体比（$^{13}\mathrm{C}, ^{2}\mathrm{H}, ^{15}\mathrm{N}, ^{18}\mathrm{O}, ^{34}\mathrm{S}, ^{37}\mathrm{Cl}, ^{81}\mathrm{Br}$ など）に基づく精密な同位体クラスター存在比（$M, M+1, M+2$）を算出。塩素や臭素を含む化合物の特徴的なパターンも忠実に再現します。
- **開裂フラグメンテーション則**: 代表的な質量分析開裂（$\alpha$ 開裂、ヘテロ原子隣接開裂、マクラファティ転位類似反応、$-\mathrm{H_2O}, -\mathrm{CO}, -\mathrm{CH_3}$ などの脱離）を評価。
- **ガウス関数によるピークブロードニング**: 離散的な $m/z$ スティック線に対し、実際の質量分析計の分解能を模したガウシアンコンボリューションを施して連続曲線を生成。

-----

## 2. インタラクティブスペクトルビューア

- **操作性**: $m/z$ 領域のズームイン・ズームアウト、ドラッグによるパン移動、カーソル追従に対応。
- **ピーク詳細表示**: 主要ピークにカーソルを合わせると、推定されるフラグメント組成、分子式、脱離した中性分子、および相対強度がポップアップ表示されます。
- **基準ピークの自動検出**: 最も強度の高い基準ピーク（Base peak, $100\%$）や分子イオンピークを自動で識別・ラベリングします。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: NMR Predictor (nmrshiftdb2)](./Plugin-NMR-Predictor-nmrshiftdb2-JP) — NMR 化学シフト予測
- [プラグイン: Compound Info Report](./Plugin-Compound-Info-Report-JP) — 分子物性・記述子の一括レポート

-----

*このページは **MS Spectrum Simulation Neo v2026.09.21** を対象に、2026-09-21 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
