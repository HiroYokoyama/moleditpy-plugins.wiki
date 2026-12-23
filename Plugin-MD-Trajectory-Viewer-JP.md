# Plugin: MD Trajectory Viewer（日本語）

**MD Trajectory Viewer** は、分子動力学の軌跡を MoleditPy で再生します。GROMACS の **XTC** と **TRR**、CHARMM / NAMD / OpenMM の **DCD** を、構造ファイル（**GRO** または **PDB**）と組み合わせて [Large System Viewer](./Plugin-Large-System-Viewer-JP) で表示します。読み込みは Python と numpy だけで行い、GROMACS も MDAnalysis も要りません。

> [!WARNING]
> **v0.1.5 以前をお使いの方は v0.1.6 へ更新してください。** 開いている構造の原子数が合えば、別のフォルダの構造でも使っていたため、軌跡が別の系の元素と結合で表示されることがありました。該当する軌跡は開き直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_md_trajectory_viewer`](https://github.com/HiroYokoyama/moleditpy_md_trajectory_viewer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL（Large System Viewer と同じく、pip でインストールした MoleditPy） |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `MD ▸ Open Trajectory...`。`.xtc`、`.trr`、`.dcd` のオープナー（`File ▸ Import`、ドラッグ＆ドロップ、コマンドライン） |
| 追加の依存関係 | なし。[Large System Viewer](./Plugin-Large-System-Viewer-JP) **0.6.0 以降**が必要 |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![The 1 ns acetate-in-water run of the MD System Builder tutorial (3,302 atoms, md.gro + md.xtc) at 500 ps](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_trajectory_viewer/main/docs/images/tutorial_xtc.png)

-----

## 1. 主な機能

- **軌跡を直接開く**: `File ▸ Import ▸ Import .dcd/.trr/.xtc (MD Trajectory Viewer)...`、ドラッグ＆ドロップ、または `moleditpy md.xtc`。原子数が同じ構造ファイルを同じフォルダから自動で見つけます。
- **`MD ▸ Open Trajectory...`**: 構造ファイルと軌跡を自分で選びます。ダイアログは両方の原子数を表示し、一致したときだけ **Open** を押せます。
- **Large System Viewer の機能をそのまま使える**: 数十万原子向けの Fast スタイル、再生、Save GIF、リボン表示、周期境界の箱（箱をまたぐ分子はつなげて表示）、ツールバーへのフレームの時刻とステップの表示（`t= 500.000 ps step 250000`）。
- **MoleditPy と連動**: 一時停止したフレームが現在の分子になり（Large System Viewer の表示専用の上限まで）、測定、書き出し、ほかのプラグインがそのまま使えます。
- **プロジェクトが軌跡を記憶**: 保存した `.pmeprj` を開くと、構造、軌跡、フレームが戻ります。
- **書き込み中の計算**: 最後の不完全なフレームは除くので、計算の実行中でも軌跡を開けます。
- **大きなファイル**: ファイルはメモリマップし、フレームのヘッダーだけで索引を作ります。各フレームは表示するときに初めて展開します。

![The Open Trajectory dialog](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_trajectory_viewer/main/docs/images/open_dialog.png)

-----

## 2. 対応ファイル

| 形式 | 書き出すプログラム | 座標 | 箱 | 時刻とステップ |
| :--- | :--- | :--- | :--- | :--- |
| `.xtc` | GROMACS、MDAnalysis、mdtraj | 圧縮形式、任意の精度 | フレームごと、三斜晶も可 | フレームごと |
| `.trr` | GROMACS | 単精度・倍精度。速度や力だけのフレームは飛ばす | フレームごと、三斜晶も可 | フレームごと |
| `.dcd` | CHARMM、NAMD、OpenMM、X-PLOR、MDAnalysis | 単精度。どちらのバイト順も、固定原子、4 次元ファイルも可 | 書かれていればフレームごと | ヘッダー（ISTART、NSAVC、DELTA）から |

構造ファイル（`.gro`、または `.pdb` / `.ent` の最初のモデル）から元素、名前、残基、結合を取り、軌跡からは座標だけを取ります。原子数が合う最初のものを次の順で選びます。Large System Viewer で開いている構造、軌跡と同じ名前のファイル（`run.xtc` → `run.gro`）、GROMACS でよく使う名前（`md`、`confout`、`prod`、`npt`、`nvt`、`em`、`conf` など）、最後にフォルダ内のほかの構造ファイルです。開いている構造が別のフォルダのもので、軌跡と同じ名前の構造ファイルがあるときは、そのファイルを使います（0.1.6）。

-----

## 3. 典型的なワークフロー

1. GROMACS を実行し、`md.gro` と `md.xtc` を同じフォルダに置く（[MD System Builder](./Plugin-MD-System-Builder-JP) と [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP) でこうした計算を用意できます）。
2. `md.xtc` を MoleditPy にドラッグする。大きな系では **Yes** を選んで Fast スタイルにする。
3. Large System Viewer のツールバーでフレームを再生する。フレームで一時停止すれば、測定や書き出しができます。
4. プロジェクトを保存する。開き直すと軌跡とフレームが戻ります。

-----

## 4. プラグイン開発者向け

読み込み機能は Large System Viewer の Trajectory API に登録されており、import なしで使えます。

- `mw.moleditpy_trajectory_readers[".xtc"](path, n_atoms)` はフレームソースを返します。`n_frames`、`read_frame(i)`（Å 単位の座標と箱）、`time(i)`、`close()` を持ちます。
- `mw.moleditpy_trajectory` は Large System Viewer のハブです。`open(structure, trajectory, frame)` で開き、`current()` で表示中のファイルとフレームを調べ、`subscribe(callback)` で変更の通知を受けます。表示中のフレームは分子の `moleditpy_trajectory` プロパティにも書かれます。
- ほかのプラグインも、同じ表に読み込み関数を加えれば新しい形式（AMBER NetCDF、LAMMPS dump など）を追加できます。

仕様の全文は [`docs/TRAJECTORY_API.md`](https://github.com/HiroYokoyama/moleditpy_large_system_viewer/blob/main/docs/TRAJECTORY_API.md) にあり、プラグインの README に使用例があります。

-----

## 利用上の注意

- Large System Viewer 0.6.0 以降のインストールが必要です。ない場合、ファイルを開く代わりにその旨を表示します。
- 構造ファイルの原子は軌跡の原子とちょうど一致している必要があります。一部の原子だけの軌跡（`compressed-x-grps`）には、`gmx trjconv -n index.ndx` でその部分の構造を書き出してください。
- GROMACS 2023 以降の大規模系向けの XTC 形式（マジックナンバー 2023）には対応していないと表示します。
- TRR の速度と力は表示しません。AMBER NetCDF、LAMMPS dump、TNG は読めません。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Large System Viewer](./Plugin-Large-System-Viewer-JP)、[Trajectory Analysis](./Plugin-Trajectory-Analysis-JP)、[MD System Builder](./Plugin-MD-System-Builder-JP)

-----

*このページは **MD Trajectory Viewer v0.1.6** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
