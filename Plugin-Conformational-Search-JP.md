# プラグイン: Conformational Search

**Conformational Search** は、RDKit の ETKDG 法で柔軟な分子の配座を探索し、力場で最適化してエネルギー順に並べ、3D で確認できるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Conformational_Search`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `3D Edit ▸ Conformational Search...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

プラグインの全一覧は [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. サンプリングと最適化

**Run Search** を押したときにエディタにある分子を探索します。3D 座標が必要で、水素は原子として追加しておいてください。離れた断片からなる分子（塩、錯体、二量体など）は探索できません。

| 項目 | 説明 |
| :--- | :--- |
| **Force Field** | MMFF94 または UFF。最初は MoleditPy 本体の設定に合わせます |
| **Conformers** | 生成する配座の数（1〜1000、既定値 30） |

配座は、実験的なねじれ角の傾向を使う ETKDG で生成します。その後、各配座を収束するまで最適化します（最大 10000 ステップ）。大きな分子では時間がかかります。

-----

## 2. 実行と中止

探索はバックグラウンドで実行され、プログレスバーが表示されます。**Stop** を押すと、それまでに最適化した配座が残ります。生成中のステップが終わるまで待つことがあります。

-----

## 3. 結果と 3D プレビュー

表には **Rank** と **Energy (kcal/mol)** がエネルギーの低い順に並びます。収束しなかった配座は順位なしで最後に「(not converged)」と表示します。エネルギーがほぼ同じ配座は 1 つにまとめます。すべて表示するには **Show All Conformers (ignore energy redundancy)** をオンにしてください。

行を選ぶと、その配座を 3D ビューで確認できます。**Close** は表示中の配座を残し、元に戻せる操作として確定します。**Esc** は探索前の構造に戻します。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: All-Trans Optimizer](./Plugin-All-Trans-Optimizer-JP) — 脂肪族鎖の直線化
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの可視化構造最適化
- [プラグイン: xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 半経験的量子力学による高精度最適化

-----

*このページは **Conformational Search v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
