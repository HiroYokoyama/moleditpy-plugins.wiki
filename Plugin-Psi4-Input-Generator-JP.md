# プラグイン: Psi4 Input Generator

**Psi4 Input Generator** は、MoleditPy の 3D 分子構造からオープンソース量子化学パッケージ [Psi4](https://psicode.org/) の入力ファイル（`.dat` または `.in`）を作成するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Psi4_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Psi4 Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 設定

- **Task**：`energy`、`optimize`、`frequency`、`gradient`。
- **Method**：scf（Hartree-Fock）、b3lyp（既定）、pbe、mp2、ccsd(t)、wB97X-D、m06-2x。
- **Basis Set**：cc-pVDZ、cc-pVTZ、aug-cc-pVDZ、def2-SVP（既定）、def2-TZVP、6-31G*、6-311G**。
- **Reference**：rhf、uhf、rohf、rks、uks。手法と多重度に合わせて切り替わります。開殻の計算には uhf、rohf、uks のどれかが必要です。scf、mp2、ccsd(t) には rhf、uhf、rohf のどれかが必要です。
- **電荷と多重度**は分子から取ります。
- **Memory**（GB）と **Threads**。

入力には、オングストローム単位の `molecule` ブロック、基底と参照を指定する `set` ブロック、タスク行を書きます。出力先は `<ファイル名>.out` です。`scf_type df` などのほかの指定は、プレビューで `set` に追加してください。

-----

## 2. プレビュー、プリセット、保存

- プレビューは編集できます。設定を変えるか **Reset/Refresh Preview** を押すと作り直されるので、手での編集は最後にしてください。
- **Save New...** でタスク、手法、基底、参照、メモリ、スレッド数に名前を付けて保存し、**Delete** で削除します。ダイアログを開いたときにプリセットは適用されません。
- **Save Input File...** の既定名は、開いているファイル名に `.dat`、または `psi4_job.dat` です。
- [Job Manager](./Plugin-Job-Manager-JP) があれば、**Submit to Cluster...** で必要に応じて保存し、Job Manager に渡してダイアログを閉じます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF 実行スクリプト生成
- [プラグイン: NWChem Input Generator](./Plugin-NWChem-Input-Generator-JP) — NWChem 入力生成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算投入管理

-----

*このページは **Psi4 Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
