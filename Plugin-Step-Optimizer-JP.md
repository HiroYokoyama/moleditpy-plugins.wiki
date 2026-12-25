# プラグイン: Step Optimizer

**Step Optimizer** は、力場による構造最適化を MoleditPy の 3D ビューにアニメーション表示するプラグインです。構造が緩和する様子を観察し、いつでも停止できます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Step_Optimizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Step Optimizer...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 1ステップごとの構造緩和

通常の最適化では最終構造だけが表示されます。Step Optimizer は計算の途中で 3D ビューを描き直すので、原子の衝突がほどける様子を観察でき、望まない方向へ進んだら途中で止められます。分子には 3D 座標が必要です。

-----

## 2. 操作

| 項目 | 説明 |
| :--- | :--- |
| **Force Field** | MMFF94s、MMFF94、UFF。最初は MoleditPy 本体の設定に合わせます |
| **Steps per frame** | 描画を更新するまでの最適化ステップ数（1〜200、既定値 1） |
| **Max move/cycle (Å)** | 1 回の更新で原子が動く距離の上限（既定値 0.50、0 は **Off**） |
| **Start** | **Stop** を押すまで実行します。収束しても自動では止まりません |
| **Stop** | 停止し、現在の構造を元に戻せる操作として確定します |
| **Close** | 現在の構造を残してダイアログを閉じます |

ダイアログには、ステップ数、力場のエネルギー（kcal/mol）、状態が表示されます。

実行中や結果を確定する前に **Esc** を押すと、最後に **Start** を押したときの座標に戻ります。**Stop** の後の **Esc** では結果が残ります。対象の分子を置き換えたりクリアしたりした場合も、最適化は停止します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — 自動配座異性体探索
- [プラグイン: Complex Molecule Untangler](./Plugin-Complex-Molecule-Untangler-JP) — モンテカルロ法による衝突解消
- [プラグイン: xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 半経験的量子力学による高精度最適化

-----

*このページは **Step Optimizer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
