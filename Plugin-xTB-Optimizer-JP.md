# プラグイン: xTB Optimizer

**xTB Optimizer** は、Grimme らの拡張タイトバインディング（xTB）法（GFN2-xTB、GFN1-xTB）で半経験的な構造最適化を行うプラグインです。Python の `tblite` ライブラリと ASE を使います。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/XTB_Optimizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ xTB Optimizer…` |
| 追加依存関係 | `tblite`, `ase`（Windows では `conda install -c conda-forge tblite-python ase` で入れます） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 設定

| 項目 | 既定値 | 説明 |
| :--- | :--- | :--- |
| **Method** | GFN2-xTB | GFN2-xTB は多重極子の静電相互作用と D4 分散力補正を含みます。GFN1-xTB は以前のパラメータで、比較に使えます |
| **Read charge and spin from the molecule** | オン | オフにすると **Charge** と **Spin multiplicity** を手で設定できます |
| **Force threshold (eV/Å)** | 0.05 | 原子にかかる力の最大値がこの値を下回ると収束です |
| **Max steps** | 500 | LBFGS のステップ数の上限です |

分子には 3D 座標と、原子として追加した水素が必要です。ダミー原子（`*`）を含む分子は計算できません。化学チェックなしで読み込んだ、金属を含む XYZ は最適化できます。

-----

## 2. 最適化の実行

**Run** を押します。最適化はバックグラウンドで実行され、ダイアログにはステップごとのエネルギーと最大の力、およびログが表示されます。

終了すると、最適化した座標が分子に反映されます。この操作は元に戻せます。**Max steps** に達しても収束しなかった場合も、最後の座標が反映されます。続けるには、もう一度 **Run** を押してください。実行中に別の分子を読み込んだ場合、結果は破棄されます。

**Cancel** を押すと次のステップで停止し、分子は変更されません。実行中の計算ステップが終わるまで待つ必要があります。

-----

## 3. インストール

PyPI には Windows 用の `tblite` の wheel がないため、conda-forge から入れてください。
```bash
conda install -c conda-forge tblite-python ase
```
Linux と macOS では pip も使えます。
```bash
pip install tblite ase
```

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PMEFF](./Plugin-PMEFF-JP) — 全元素（Z=1–118）対応の汎用力場
- [プラグイン: Conformational Search](./Plugin-Conformational-Search-JP) — ETKDG 法による配座異性体探索
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの可視化構造最適化

-----

*このページは **xTB Optimizer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
