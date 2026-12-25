# プラグイン: Complex Molecule Untangler

**Complex Molecule Untangler** は、結合の回転をモンテカルロ法で探索し、混み合った 3D 構造の立体衝突を和らげるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Complex_Molecule_Untangler`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Complex Molecule Untangler` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit を使用） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. できること

大まかな作図や 2D から 3D への変換では、柔軟な分子の一部どうしがめり込むことがあります。このプラグインは単結合まわりのより良い回転角を探し、力場や DFT の最適化を始めやすい構造にします。

-----

## 2. 使い方

1. 3D 座標のある分子を読み込みます。
2. **Plugin ▸ Complex Molecule Untangler** を選びます。
3. **Force Field**（MMFF94 または UFF。最初は MoleditPy 本体の設定に合わせます）と **Max Iterations**（100〜10000、既定値 500）を設定します。
4. **Untangle Molecule** を押します。

1 回の試行では、結合を 1 つ無作為に選んで無作為な角度に回し、力場エネルギーが下がるときだけ採用します。最後に短い最適化を行います。結果は元に戻せます。最後のエネルギーは「Final Score」として表示します。実行中に分子を変更した場合、結果は破棄されます。

対象の分子に MMFF94 のパラメータがないときは、UFF を選んでください。

-----

## 3. 制限

回すのは回転できる結合だけです。環の結合と、アミド・エステル・アミジンの結合は変えません。重なった別々の分子は引き離しません。結び目や互いに通り抜けた環は、この方法では解けません。探索は無作為なので、実行のたびに結果が変わります。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: All-Trans Optimizer](./Plugin-All-Trans-Optimizer-JP) — 脂肪族鎖の直線化
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの力場構造緩和
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 配座異性体の体系的探索

-----

*このページは **Complex Molecule Untangler v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
