# Plugin: GROMACS Input Generator（日本語）

**GROMACS Input Generator** は、MoleditPy で開いている分子や MD 系から、そのまま実行できる GROMACS の入力一式を書き出します。周期ボックス付きの座標、`moleditpy-mdff` 力場ファイルから作るトポロジー、エネルギー最小化・平衡化・本計算の `.mdp`、インデックスファイル、実行スクリプトです。オプションを変えるたびに、すべてのファイルがプレビューに反映されます。

> [!WARNING]
> **v0.2.3 以前をお使いの方は v0.2.4 へ更新してください。** 以前のバージョンでは、読めない力場ファイルや分子に合わない力場ファイルは表示されるだけで、組み込みの水や、別の原子に割り当てたパラメータで入力が書き出されていました。また、溶質の位置拘束が有機溶媒の分子にもかかり、重水素などの同位体は天然の質量になっていました。該当する入力は作り直し、計算をやり直してください。
>
> **v0.2.2 以前をお使いの方は v0.2.3 へ更新してください。** ダイアログを開いたまま 3D ビューで原子を動かすと、最後のプレビュー時の座標が保存されることがありました。該当するファイルは書き出し直してください。非対称単位しか読めなかった結晶、空孔、部分占有、重水素についても警告が表示されるようになりました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gromacs_input_generator`](https://github.com/HiroYokoyama/moleditpy_gromacs_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ GROMACS Input (.gro/.top/.mdp)...` |
| 追加の依存関係 | なし（GROMACS は書き出したファイルの実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MD 計算の流れ全体については [MD System Builder](./Plugin-MD-System-Builder-JP) を参照してください。

![Topology preview](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gromacs_input_generator/main/docs/images/dialog_system_topology.png)

-----

## 1. 書き出すファイル

- `conf.gro`：ボックスは分子の `moleditpy_cell`（三斜晶も可）、CIF Viewer のセル、余白付きの外接ボックス、または長さと角度の直接指定から取ります。余白の既定値は片側 1.2 nm です（0.2.5。以前は 1.0 nm）。
- `topol.top` と、分子タイプごとの `.itp`。
- `em.mdp`、`nvt.mdp`、`npt.mdp`、`md.mdp`。
- `index.ndx`：System、Protein、Water、Ion、Water_and_ions、non-Water_and_ions、Other、non-Water の各グループ。
- `run.sh` と `run.bat`：`gmx grompp` と `gmx mdrun` を段階ごとに順に実行します。

**Save files...** でフォルダーに保存します。

-----

## 2. トポロジー

分子は結合から（結合がなければ距離から）分けます。同一の分子は 1 つの `[ moleculetype ]` を共有し、連続するコピーは `[ molecules ]` の 1 行で数えます。GROMACS は分子ごとに原子が連続している必要があるため、散らばった原子は並べ替えます。その場合はダイアログに表示され、`conf.gro` と `index.ndx` も新しい順序になります。

パラメータは次の順に取ります。

1. **`moleditpy-mdff` ファイル**（`*.mdff.json`）：[Force Field Builder](./Plugin-Force-Field-Builder-JP) が書き出したものです。元素が分子と一致するかを確認します。調和型の結合と角度、周期型の proper（funct 9）・improper（funct 4）ねじれ、ファイルの fudge 係数による 1-4 ペア、拘束、SETTLE の水を書き出します。結合則 1・2・3 に対応します。原子名はファイルから取るので、タンパク質は PDB の原子名を保ちます。読めないファイルや分子に合わないファイルがあると **Save files...** は止まります（0.2.4）。
2. **組み込みの表**：ファイルが扱わないものに使います。TIP3P または SPC/E の水（剛体、SETTLE。`-DFLEXIBLE` で調和型の結合に切り替え）と単原子イオン（Joung-Cheatham の Li, Na, K, Rb, Cs, F, Cl, Br, I、Li-Merz 12-6 の Mg, Ca, Sr, Ba, Zn）で、選んだ水モデルに合わせた値です。
3. **スケルトン**：それ以外の分子には、原子と結合と `TODO` 印だけの `.itp` を書きます。パラメータを付けるまで `grompp` が意図的に止まります。

位置拘束をオンにすると、拘束する分子タイプごとに拘束ファイルを書き、平衡化の段階で `-DPOSRES` により有効にします。10 個を超える分子タイプは溶媒とみなして拘束しません。「Restrained types」で指定もできます（0.2.4）。

-----

## 3. ボックス

右手系のセルは、座標と一緒に GROMACS の向き（a を x 軸、b を xy 平面）へ回転し、GROMACS の制限内に縮約します。カットオフがボックスの最小幅の半分を超える場合は、`grompp` の前に知らせます。

MoleditPy は元に戻す操作とプロジェクト保存で `moleditpy_cell` プロパティを落とします。プラグインは最後に見たセルを覚えてプロジェクトに保存し、読み込み後に原子数が一致すれば分子に戻します。`moleditpy_cell` の記録は正しい場合にだけ使います：有限で縮退していない 3×3 の格子、`pbc` があればちょうど3つの真偽値（省略時は全方向周期）、`origin` があれば3つの有限値。形式が崩れた記録は推測で補わずに無視します（以前は不正な `pbc` を全方向周期として読んでいました）。

![Box and coordinates](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gromacs_input_generator/main/docs/images/dialog_box_gro.png)

-----

## 4. MD の段階

エネルギー最小化（steep、cg、l-bfgs）、NVT（速度を生成）、NPT、本計算（直前のチェックポイントから継続）。温度、圧力、時間刻み、拘束、熱浴（V-rescale、Nose-Hoover、Berendsen、または sd 積分器）、圧力浴（C-rescale、Parrinello-Rahman、Berendsen。NPT 平衡化は常に C-rescale）、カップリングの種類、PME または反応場、カットオフ、出力頻度、熱浴グループの分割、位置拘束を編集できます。段階ごとに `.mdp` の行を追加することもできます。プリセットはプラグインの隣の `settings.json` に保存します。

`gmx`（または `gmx_mpi`）が `PATH` にあれば、**Check with gmx grompp** で最初の段階の `grompp` を一時フォルダーで実行し、その出力を表示します。

-----

## 5. 典型的なワークフロー

1. [MD System Builder](./Plugin-MD-System-Builder-JP) で系を組み立てる（溶媒和、イオン）。
2. [Force Field Builder](./Plugin-Force-Field-Builder-JP) でパラメータを付け、`system.mdff.json` を保存する。
3. `File ▸ Export ▸ GROMACS Input...` を開き、`.mdff.json` を読み込んで段階を設定し、プレビューを確認する。
4. **Save files...** で保存し、GROMACS のある環境で `run.sh`（または `run.bat`）を実行する。[Job Manager](./Plugin-Job-Manager-JP) から投入することもできます。
5. 軌跡を変換して（`gmx trjconv -o traj.gro`）、[Large System Viewer](./Plugin-Large-System-Viewer-JP) と [Trajectory Analysis](./Plugin-Trajectory-Analysis-JP) で開く。

-----

## 6. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD System Builder](./Plugin-MD-System-Builder-JP)、[Force Field Builder](./Plugin-Force-Field-Builder-JP)
- [LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP)

-----

*このページは **GROMACS Input Generator v0.2.5** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
