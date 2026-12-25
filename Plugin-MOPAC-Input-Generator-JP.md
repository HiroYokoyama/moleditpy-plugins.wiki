# プラグイン: MOPAC Input Generator

**MOPAC Input Generator** は、MoleditPy の 3D 分子構造から [MOPAC](http://openmopac.net/) の半経験的分子軌道計算用入力ファイル（`.mop` / `.dat`）を作成するプラグインです。タスクのテンプレート、キーワード行、プリセット、編集できるプレビューを備えます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Mopac_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ MOPAC Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 設定

- **Template**：キーワード行に出発点を入れます。構造最適化（PM7、PM6、AM1）、一点計算（PM7、`1SCF`）、熱力学量（PM7）、遷移状態（PM7 `TS`）から選びます。
- **Keywords**：1行目です。既定は `PM7 PRECISE` です。ほかの手法や MOPAC のキーワードはここに入力します。例：`PM6-D3H4`、`EPS=78.4`（COSMO 溶媒）、`GEO-OK`。
- **Disable Symmetry (NOSYM)** と、**Title**、**Comment** の行があります。
- **電荷と多重度**は分子から取ります。専用の欄で指定してください。キーワード行の `CHARGE`、`MS`、スピン状態の指定は置き換えられます。開殻では、`UHF`、`RHF`、`C.I.` を指定していなければ `UHF` を付けます。高スピンの `RHF` には `C.I.` が必要で、`UHF` は `RHF` や `C.I.` と併用できません。

熱力学量のテンプレートは 2 つのジョブを書きます。`PM7 PRECISE` の構造最適化と、その構造での `PM7 PRECISE OLDGEO FORCE THERMO` です。

-----

## 2. プレビュー、プリセット、保存

- プレビューは編集できます。設定を変えるか **Reset/Refresh Preview** を押すと作り直されるので、手での編集は最後にしてください。
- **Save New...** でキーワード、タイトル、コメント、NOSYM の指定に名前を付けて保存し、**Delete** で削除します。ダイアログを開いたときにプリセットは適用されません。
- **Save Input File...** の既定名は、開いているファイル名に `.mop`、または `mopac_job.mop` です。
- [Job Manager](./Plugin-Job-Manager-JP) があれば、**Submit to Cluster...** で必要に応じて保存し、Job Manager に渡してダイアログを閉じます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS 計算入力の作成
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF 実行スクリプトの作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — MOPAC 計算のクラスタ・ローカルキュー投入管理

-----

*このページは **MOPAC Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
