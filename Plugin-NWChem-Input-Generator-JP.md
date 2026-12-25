# プラグイン: NWChem Input Generator

**NWChem Input Generator** は、MoleditPy の 3D 分子構造から高機能計算化学ソフトウェア [NWChem](https://nwchemgit.github.io/) の入力ファイル（`.nw`）を生成するプラグインです。DFT、Hartree-Fock、電子相関の計算に対応します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/NWChem_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ NWChem Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 設定

- **Theory Module**：`dft`、`scf`（Hartree-Fock）、`mp2`、`ccsd`、`tce`（Tensor Contraction Engine による CCSD）。NWChem の `ccsd` は閉殻専用なので、開殻の `ccsd` は `tce` として書きます。
- **DFT Functional**：b3lyp、pbe0、pbe96、blyp、lda、tpss、m06、m06-2x。
- **Task Operation**：energy、optimize（既定）、freq、gradient、saddle。NWChem に解析的な微分がない場合は `numerical` を付けます。
- **Basis Set**：6-31G*、6-311G**、cc-pVDZ、cc-pVTZ、def2-SVP、def2-TZVP。選んだ基底に NWChem がその元素を持たない場合は、入力を作りません。
- **重元素**：Kr より重い元素があると def2 基底を使うよう表示し、対応する有効内殻ポテンシャル（`def2-ecp`）を書きます。
- **電荷と多重度**は分子から取ります。電子相関の手法は `scf` ブロックのスピン状態を使います。
- **Title** と **Start/Scratch Name**：start 名に空白は使えません。保存時にファイル名へ置き換わるため、ファイル名にも空白を入れないでください。

座標は `noautosym` を付けてオングストロームで書きます。`memory` 行は書きません。必要ならプレビューで追加してください。

-----

## 2. プレビュー、プリセット、保存

- プレビューは編集できます。設定を変えるか **Reset/Refresh Preview** を押すと作り直されるので、手での編集は最後にしてください。
- **Save New...** で計算設定、タイトル、start 名に名前を付けて保存し、**Delete** で削除します。ダイアログを開いたときにプリセットは適用されません。
- **Save Input File...** の既定名は、開いているファイル名に `.nw`、または `nwchem_job.nw` です。
- [Job Manager](./Plugin-Job-Manager-JP) があれば、**Submit to Cluster...** で必要に応じて保存し、Job Manager に渡してダイアログを閉じます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS 入力作成
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF スクリプト作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算投入管理

-----

*このページは **NWChem Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
