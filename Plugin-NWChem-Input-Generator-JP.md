# プラグイン: NWChem Input Generator

**NWChem Input Generator** は、MoleditPy の 3D 分子構造から高機能計算化学ソフトウェア [NWChem](https://nwchemgit.github.io/) の入力ファイル（`.nw`）を生成するプラグインです。DFT、HF/SCF、高精度電子相関計算、重元素擬ポテンシャルの注意喚起を提供します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/NWChem_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ NWChem Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 計算モジュールとタスク指示子

- **計算モジュール**:
  - `dft`: 密度汎関数法（B3LYP, PBE96, PBE0, M06, CAM-B3LYP など）。
  - `scf`: ハートリー・フォック法（RHF, UHF, ROHF）。
  - `mp2`: メラー・プレセット摂動法。
  - `ccsd`: 結合クラスター法。
  - `tce`: テンソル収縮エンジン（Tensor Contraction Engine）。
- **タスク指示子**: `task <theory> energy`, `task <theory> optimize`, `task <theory> freq`, `task <theory> gradient`, `task <theory> saddle`。

-----

## 2. 基底関数と重元素の自動検出

- **標準基底関数**: 6-31G, 6-31G*, 6-311G**, cc-pVDZ, cc-pVTZ, def2-SVP, def2-TZVP, STO-3G。
- **重元素チェック機能**: 構造中に遷移金属や重元素（$Z > 36$）が含まれる場合、有効内殻ポテンシャル（ECP）や相対論的擬ポテンシャル基底（`lanl2dz` や `def2-ecp` など）の必要性を自動的に判定してユーザーに通知します。

-----

## 3. 幾何構造ブロックとリソース指定

- **`geometry ... end`**: オングストローム単位の直交座標を出力。座標の勝手な再配向や対称化を防ぐため、`units angstroms` とともに `noautoz noautosym` を自動設定。
- **`memory` 指定**: スタック・ヒープ・全体配列を含めたメモリ使用量の上限を設定可能。
- **ユーザープリセットとプレビュー**: シンタックスプレビュー画面および設定プリセットの保存・再利用機能。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: GAMESS Input Generator](./Plugin-GAMESS-Input-Generator-JP) — GAMESS 入力作成
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF スクリプト作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算投入管理

-----

## 現在の動作とデータの扱い

DFT の汎関数選択から、対応する NWChem の XC キーワードを生成します。電子相関法のスピン参照状態は SCF ブロックで指定します。`start` 名は空でなく空白を含まないファイル名トークンが必要で、不正な選択は書き込み前に通知します。

-----

*このページは **NWChem Input Generator v2026.10.12** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
