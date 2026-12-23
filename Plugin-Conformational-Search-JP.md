# プラグイン: Conformational Search

**Conformational Search** は、RDKit の実験的トーション角知識を組み込んだ距離幾何法（ETKDG: Experimental Torsion-angle Knowledge Distance Geometry）を用いて柔軟な分子の配座空間をサンプリングし、力場最適化された低エネルギー配座異性体をエネルギー順にランキングして 3D 表示するプラグインです。

> [!WARNING]
> **v2026.10.19 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、各配座の最適化が 200 ステップで打ち切られていました。約 50 原子以上の分子ではほとんどが未収束で、エネルギーが最大 35 kcal/mol 高く、1 位が最安定とは限りませんでした。該当する分子の探索はやり直してください。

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

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. ETKDG サンプリングと力場最適化

- **ETKDG 手法**: ケンブリッジ結晶構造データベース（CSD）から得られた実験的な二面角の優先傾向を距離幾何法に反映させ、化学的に妥当な初期配座集団を高速生成。
- **力場によるエネルギー最小化**: 生成された各配座に対して MMFF94 または UFF 力場（MoleditPy 本体の「3D 最適化」で選択されている力場）を適用して精密緩和。
- **生成配座数の指定**: サンプリングする配座候補の生成数（既定値: 30 個）をダイアログから自由に設定可能。
- **相対エネルギーの算出**: 最も安定な最安定配座に対する相対エネルギー差（$\Delta E$, $\mathrm{kcal/mol}$）を自動計算。

-----

## 2. スレッド実行と安全な中断

- **非同期バックグラウンド処理**: 配座探索および力場計算は独立したスレッドで実行され、プログレスバーに進捗状況が表示されます。探索中もエディタの画面操作が妨げられることはありません。
- **中断（Stop）ボタン**: 計算に時間がかかる場合、いつでも処理を中断可能。中断時点までに最適化が完了している配座群はそのまま保持され、結果テーブルに一覧表示されます。

-----

## 3. 結果テーブルと 3D ビューア連動

- **ランキング表示**: 配座番号、絶対エネルギー、相対エネルギー差（$\Delta E$）、RMSD 値を表形式で確認できます。
- **クリックで即座に 3D プレビュー**: テーブルの行をクリックするだけで、該当する立体配座が 3D ビューア（PyVista）上に瞬時に切り替わります。
- **分子モデルへの適用**: 目的の安定配座を選択して確定ボタンを押すことで、MoleditPy の作業キャンバスへその立体配座を反映できます。

-----

## 利用上の注意

探索開始時の分子を使い、有限のエネルギー値で配座を順位づけします。キャンセルは配座生成の完了まで待つ場合があります。各配座は収束するまで最適化します（最大 10000 ステップ）。収束しない配座は順位なしで最後に「(not converged)」と表示します（2026.12.23）。大きな分子では以前より時間がかかります。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: All-Trans Optimizer](./Plugin-All-Trans-Optimizer-JP) — 脂肪族鎖の直線化
- [プラグイン: Step Optimizer](./Plugin-Step-Optimizer-JP) — 1ステップずつの可視化構造最適化
- [プラグイン: xTB Optimizer](./Plugin-xTB-Optimizer-JP) — 半経験的量子力学による高精度最適化

-----

*このページは **Conformational Search v2026.12.23** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
