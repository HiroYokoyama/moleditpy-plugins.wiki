# プラグイン: Complex Molecule Untangler

**Complex Molecule Untangler** は、モンテカルロ（Monte Carlo）アルゴリズムを用いて、3D 分子構造における極端な立体衝突、原子同士の空間的重なり、および絡まり合ったトポロジーを自動的に解消・アンタングル（ほぐす）プラグインです。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.24 へ更新してください。** アミド結合とエステル結合も回転していたため、cis と trans が入れ替わることがありました。処理した構造を確認してください。実行中に分子を変えると、結果が新しい分子を置き換えていました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Complex_Molecule_Untangler`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Complex Molecule Untangler...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 課題：深刻な立体障害と勾配法力場の破綻

古いファイル形式からのインポート時や、手動で描いたラフなスケッチの 3D 化、複数の分子フラグメントを同一座標付近に貼り付けた直後などでは、原子間距離が極端に近接（$r < 0.5\ \mathrm{\AA}$）してしまうことがあります。
このような縮退構造に対して：
- 通常の勾配法に基づく力場（MMFF94, UFF）を適用すると、van der Waals 反発項（$\sim r^{-12}$）が発散（ゼロ除算）し、原子座標が空間中に吹き飛ぶ「座標破綻」が発生します。
- DFT などの量子化学計算でも SCF が発散して計算不能になります。

-----

## 2. モンテカルロ法による絡まり解消

本プラグインは確率的なモンテカルロ探索によって衝突を穏やかに解消します：
- 非結合原子ペア間の距離行列を評価し、重大な立体衝突領域を特定。
- 回転可能結合のランダムなトーション角回転やフラグメントの剛体変位を試行。
- ファンデルワールス重複ペナルティが減少する配置を受理していくことで、絡まった大環状化合物、カテナン、かご状構造を無理なくほぐします。
- 衝突が解消された正常な初期構造が得られるため、その後の通常の力場最適化や DFT 計算が安定して動作するようになります。

-----

## 3. 主な活用場面

- 2つの分子をコピー＆ペーストした際に同一空間に重なってしまったとき。
- 2D から 3D への変換時に大環状配座が結び目状に絡まってしまったとき。
- 通常の「3D 最適化」を実行すると構造が異常変形してしまうときの前処理。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: All-Trans Optimizer](./Plugin-All-Trans-Optimizer-JP) — 脂肪族鎖の直線化
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの力場構造緩和
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 配座異性体の体系的探索

-----

*このページは **Complex Molecule Untangler v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
