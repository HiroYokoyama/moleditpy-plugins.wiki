# Plugin: LAMMPS Input Generator（日本語）

**LAMMPS Input Generator** は、MoleditPy で開いている構造から LAMMPS のデータファイルと対応する `in.*` スクリプトを書き出します。2 つのファイルをライブでプレビューし、保存前に確認項目の一覧を表示します。

> [!WARNING]
> **v0.2.3 以前をお使いの方は v0.2.4 へ更新してください。** 以前のバージョンでは、周期系の入力に長距離の分散力補正が何の表示もなく入っておらず、圧力と NPT の密度がずれていました。Berendsen 圧力浴の NPT は体積弾性率 10 atm という柔らかすぎる値を使い、UFF では PF6-、PF5、八面体型の金属中心の形が崩れ、剛体の水や SHAKE は Langevin 熱浴より先に適用されていました。該当する入力は作り直し、計算をやり直してください。
>
> **v0.2.2 以前をお使いの方は v0.2.3 へ更新してください。** ダイアログを開いたまま 3D ビューで原子を動かすと、最後のプレビュー時の座標が保存されることがありました。該当するファイルは書き出し直してください。非対称単位しか読めなかった結晶、空孔、部分占有、重水素についても警告が表示されるようになりました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_lammps_input_generator`](https://github.com/HiroYokoyama/moleditpy_lammps_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ LAMMPS Input (data + in script)...` |
| 追加の依存関係 | なし（LAMMPS は書き出したファイルの実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MD 計算の流れ全体については [MD System Builder](./Plugin-MD-System-Builder-JP) を参照してください。

![Input script preview with an mdff force field](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_lammps_input_generator/main/docs/images/dialog_mdff_input_script.png)

-----

## 1. 力場の取得元

- **moleditpy-mdff ファイル**：[Force Field Builder](./Plugin-Force-Field-Builder-JP) が書き出したものです。電荷、Lennard-Jones、結合、角度、proper・improper ねじれ、剛体の水と拘束を、GROMACS の単位から LAMMPS の `real` 単位へ変換します。原子はファイルの `system` リストの順に並んでいる必要があります。分子タイプが 1 つだけのファイルは原子数で対応づけます。
- **RDKit の UFF**：RDKit の UFF から結合・角度・ねじれ・反転項を取り、電荷は Gasteiger、MMFF94、ゼロから選びます。角度の cos 項は調和型で近似するため、UFF は簡単な試験用で、本計算向けではありません。
- **ReaxFF などのポテンシャル**：`atomic` または `charge` 形式のデータファイルと、手持ちのポテンシャルファイル（`ffield.*`、`*.eam`、`*.tersoff` など）を指すスクリプトの雛形を書き出します。

mdff の項と LAMMPS のスタイルの対応：

| mdff | LAMMPS（`real`） |
| :--- | :--- |
| 結合 `k`、`r0` | `bond_style harmonic` |
| 角度 `k`、`theta0` | `angle_style harmonic` |
| ねじれ | `dihedral_style charmm`（weight 0）。位相が整数度でなければ `fourier` |
| 位相 0 または 180 の improper | `improper_style cvff`。それ以外の improper は dihedral として書く |
| `combination_rule` 2 / 1, 3 | `pair_modify mix arithmetic` / `geometric` |
| `fudge_lj`、`fudge_qq` | `special_bonds lj 0 0 f coul 0 0 f` |
| SETTLE の水、拘束 | `fix shake` |

電荷のある周期系は `lj/cut/coul/long` と `pppm`（または `ewald`）、非周期のボックスは `lj/cut/coul/cut` と shrink-wrap 境界を使います。全方向に周期的なボックスでは長距離の分散力補正（`pair_modify tail yes`）を入れます（0.2.4 から既定でオン。チェックボックスで変更できます）。

-----

## 2. ボックス

ボックスは次の順に取ります：分子の `moleditpy_cell` プロパティ、[CIF Viewer](./Plugin-CIF-Viewer-JP) で開いている構造のセル、ユーザーが設定したボックス（分子の周りの余白、または長さと角度。周期・非周期）。三斜晶セルは LAMMPS の制限形式に回転し、LAMMPS が受け付けない傾き因子は縮約し、原子は分子が切れないイメージフラグ付きでボックス内に折り返します。MoleditPy は元に戻す操作と保存で `moleditpy_cell` を落とすため、プラグインがセルをプロジェクトに保存します。`moleditpy_cell` の記録は正しい場合にだけ使います：有限で縮退していない 3×3 の格子、`pbc` があればちょうど3つの真偽値（省略時は全方向周期）、`origin` があれば3つの有限値。形式が崩れた記録は推測で補わずに無視します（以前は不正な `pbc` を全方向周期として読んでいました）。

-----

## 3. 実行条件・出力・確認

- **実行条件**：最小化、NVE、NVT、NPT。熱浴は Nose-Hoover、Langevin、CSVR、Berendsen、圧力浴は Nose-Hoover または Berendsen（iso、aniso、三斜晶なら tri）。MD 前の最小化、水素への結合の SHAKE、温度、圧力、時間刻み、ステップ数、乱数シード。
- **出力**：thermo の間隔、元素記号付きの複数フレーム XYZ ダンプ（[Large System Viewer](./Plugin-Large-System-Viewer-JP) で開けます）またはカスタム `lammpstrj`、リスタートファイル、最後の `write_data` / `write_restart`。
- **確認**：データファイルの個数とタイプ番号、電荷の中性、カットオフに対するボックスの大きさ、SHAKE クラスターの制限、周期性のない NPT、大きすぎる時間刻み。
- **0 ステップの確認**：`lmp`（または `lmp_serial`、`lmp_mpi` など）が `PATH` にあるか指定されていれば、一時フォルダーで `run 0` を実行し、LAMMPS のエラーと警告を表示します。

プリセットはプラグインの `settings.json` に保存します。

![Run tab and the checks](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_lammps_input_generator/main/docs/images/dialog_run_checks.png)

-----

## 4. 典型的なワークフロー

1. [MD System Builder](./Plugin-MD-System-Builder-JP) で系を組み立て、[Force Field Builder](./Plugin-Force-Field-Builder-JP) でパラメータを付ける。
2. `File ▸ Export ▸ LAMMPS Input...` を開き、力場の取得元を選ぶ。
3. **Box** タブでセルを確認し、**Run** と **Output** タブを設定して、**Checks** タブを読む。
4. **Save Files...**（Ctrl+S）で `<job>.data` と `in.<job>` を書き出し、`lmp -in in.<job>` で実行する。

使う LAMMPS パッケージ：MOLECULE（常に）、KSPACE（`pppm`、`ewald`）、RIGID（`fix shake`）、EXTRA-MOLECULE（`dihedral_style fourier`）、EXTRA-FIX（`fix temp/csvr`）、REAXFF（ReaxFF）。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD System Builder](./Plugin-MD-System-Builder-JP)、[Force Field Builder](./Plugin-Force-Field-Builder-JP)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP)

-----

*このページは **LAMMPS Input Generator v0.2.4** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
