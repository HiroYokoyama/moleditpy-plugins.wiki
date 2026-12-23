# プラグイン: NWChem Input Generator

**NWChem Input Generator** は、MoleditPy の 3D 分子構造から高機能計算化学ソフトウェア [NWChem](https://nwchemgit.github.io/) の入力ファイル（`.nw`）を生成するプラグインです。DFT、HF/SCF、高精度電子相関計算、重元素擬ポテンシャルの注意喚起を提供します。

> [!WARNING]
> **v2026.11.14 以前をお使いの方は v2026.12.24 へ更新してください。** Rb 以降の元素を含む def2 のジョブには有効内殻ポテンシャルがなく、結果は誤りです。入力を作り直して計算し直してください。`6-311G**` は Psi4 や Gaussian と同じ球面調和型になりました。以前のエネルギーと混ぜて比べないでください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/NWChem_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ NWChem Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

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
- **重元素チェック機能**: 構造中に遷移金属や重元素（$Z > 36$）が含まれる場合、def2 基底を使うよう知らせます。def2 基底では、対応する有効内殻ポテンシャル（`def2-ecp`）を入力に書きます。選んだ基底に NWChem がその元素を持たない場合は、入力を作りません（2026.12.24）。

-----

## 3. 幾何構造ブロックとリソース指定

- **`geometry ... end`**: オングストローム単位の直交座標を出力。座標の勝手な再配向や対称化を防ぐため、`units angstroms` とともに `noautoz noautosym` を自動設定。
- **`memory` 指定**: スタック・ヒープ・全体配列を含めたメモリ使用量の上限を設定可能。
- **ユーザープリセットとプレビュー**: シンタックスプレビュー画面および設定プリセットの保存・再利用機能。ダイアログを開いたときにプリセットは適用されません。使うものを一覧から選びます（2026.12.24）。

-----

## 利用上の注意

DFT の選択に対応する XC キーワードを生成します。電子相関法は SCF ブロックのスピン参照状態を使用します。`start` 名には空白を含まないファイル名トークンを入力します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。入力ファイルを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS 入力作成
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF スクリプト作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算投入管理

-----

*このページは **NWChem Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
