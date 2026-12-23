# Plugin: MD System Builder（日本語）

**MD System Builder** は、分子動力学用の周期系を組み立てます。PDB ファイルからのタンパク質の準備、セルの設定、分子の充填、水とイオンによる溶媒和、セルの編集ができます。描いた分子や PDB ファイルから、そのまま実行できる GROMACS・LAMMPS・OpenMM の入力までを MoleditPy の中で作る一連のプラグインの最初の 1 つで、MoleditPy 以外に何も要りません。

> [!WARNING]
> **v0.3.7 以前をお使いの方は v0.3.8 へ更新してください。** 以前のバージョンでは、メッセージなしで誤った系ができることがありました。**Wrap atoms** でセルの境界で切れた分子は Supercell、Set cell、Solvate、Pack で壊れたままになり、Prepare Protein は MSE などの修飾残基の隣に電荷を持つ鎖の末端を作り、PDB ファイルのイオンは対イオンを加えるときに中性と数えられ、箱より大きい溶質も受け付けていました。該当する系は作り直してください。
>
> **v0.3.6 以前をお使いの方は v0.3.7 へ更新してください。** 以前のバージョンでは、水以外の分子での **Solvate** が、警告なしで指定より明らかに低い密度になっていました（30 Å の箱のメタノールで 58 %）。密度が落ち着くまで NPT を行ったものを除き、箱を作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_md_system_builder`](https://github.com/HiroYokoyama/moleditpy_md_system_builder) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `MD ▸ MD System Builder...`（5 つのタブを持つドックパネル） |
| 追加の依存関係 | なし |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

**スクリーンショット付きチュートリアル**（英語）：水中の酢酸イオンを、描画から GROMACS の実行、軌跡の解析まで — [Web ページ](https://hiroyokoyama.github.io/moleditpy_md_system_builder/docs/tutorial_acetate_in_water.html) または [GitHub](https://github.com/HiroYokoyama/moleditpy_md_system_builder/blob/main/docs/tutorial_acetate_in_water.md)。

![チュートリアルの GROMACS 計算：酢酸イオンと水、1 ns を 50 ps ごとに Large System Viewer で再生](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/water_trajectory.gif)

![Solvated acetate with counter-ions](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/solvate.png)

-----

## 1. MoleditPy での MD 計算の準備

```
  溶質を描く・開く（または PDB ファイル）
           |
  1  MD System Builder           タンパク質の準備、セル、充填、水とイオン
           |
  2  Force Field Builder         パラメータと電荷  ->  system.mdff.json
           |
  3  GROMACS Input Generator     conf.gro, topol.top, .itp, .mdp, run.sh
     LAMMPS Input Generator      データファイル, in スクリプト
     OpenMM Script Generator     run_<name>.py, PDB, ForceField XML

  Large System Viewer            各段階の表示（必須）
  Trajectory Analysis            計算後の RDF, MSD, RMSD, Rg など
```

| プラグイン | 役割 |
| :--- | :--- |
| **MD System Builder** | タンパク質の準備、周期セル、充填、イオン付きの溶媒和 |
| [Large System Viewer](./Plugin-Large-System-Viewer-JP) | 組み立てた系の表示（溶媒和した箱は数万原子になるため必須） |
| [Force Field Builder](./Plugin-Force-Field-Builder-JP) | パラメータと電荷、`*.mdff.json` |
| [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP) | MD エンジンごとに 1 つ |
| [Trajectory Analysis](./Plugin-Trajectory-Analysis-JP) | 計算後の解析 |

セルは分子プロパティ `moleditpy_cell` として、力場は `moleditpy-mdff` JSON としてプラグイン間を受け渡すので、各段階は単独でも使えます。

-----

## 2. Protein タブ

PDB ファイルから開いたタンパク質を、Amber ff14SB での MD 用に準備します。ff14SB は Force Field Builder が適用します（0.2.0）。

- **pH 7 の水素**：すべての水素を残基テンプレートから作り直すので、水素がすべてある・一部ある・ないファイルのどれでも同じ結果になります。Lys、Arg、Asp、Glu と鎖の末端は電荷を持ちます。ヒスチジンは **Histidine** で選んだ状態（HIE、HID、HIP）にしますが、ファイルで HID / HIE / HIP と名付けられているか環の水素がある場合はその状態を保ちます。ASH、GLH、LYN、CYM という名前の残基もその状態を保ちます。
- **鎖の末端と切れ目**：C と N が 2.0 Å より近い残基は 1 本の鎖とし、離れていれば電荷を持つ末端で新しい鎖を始めます。末端の OXT がなければ加えます。鎖の中に修飾残基があると、その名前を示して止まります。MSE は MET に変換できます（0.3.8）。
- **ジスルフィド**：硫黄同士が 2.5 Å より近いシステインを結合します（CYX）。
- **欠けた重原子**：テンプレートから、ある原子に合わせて配置して加えます。
- **代替位置**：重複した原子は最初のものだけを残します。
- **水とほかのグループ**：結晶水は既定で除きます。イオン、配位子、添加物は **Remove other groups** をオンにしない限り残します。

レポートには、残基、鎖、加えた水素と原子、ヒスチジンの状態、ジスルフィド、切れ目、除いたグループ、正味の電荷を表示します。水素を除いた crambin と protein G で確認済みです。作り直した水素は元の位置から中央値 0.03 Å 以内で、tleap は警告なしで読み込みました。この方法で準備して溶媒和したリゾチーム（27,936 原子）は、GROMACS で最小化、NVT、NPT、MD を最後まで実行できました。

-----

## 3. Box・Pack・Solvate・Cell tools

- **Box**：長さと角度、3 本のベクトル、原子の外接ボックスと余白（立方体にもできる）、または [CIF Viewer](./Plugin-CIF-Viewer-JP) の構造からセルを設定するか、セルを消します。原子をセルの中心に移せます。
- **Pack**：Packmol 風のランダム充填を numpy で行います。成分は現在の分子、SMILES（RDKit で 3D 化）、MOL/SDF/XYZ/PDB ファイル。個数、または目標密度とモル比から求めた個数。周期境界をまたいで確認する最小距離。再現可能なシード付きのランダムな向き。固定する溶質（任意）。成分ごとの領域（球やスラブの内側・外側）。配置できた数を報告する再試行の上限。
- **Solvate**：溶質の周りのボックス、長さの直接指定、または既存のセル。水は平衡化済みの TIP3P の箱をセルに敷き詰めます（三斜晶も可。0.97-1.00 g/cm³）。任意の SMILES 分子を指定密度で使うこともできます。溶質から 2.4 Å 以内の溶媒は除きます。Na⁺/Cl⁻ または K⁺/Cl⁻ で溶質を中和し塩濃度に合わせます。イオンは溶質や互いから 5 Å 以上離して置きます。ステータス行に、指定と実際の個数・密度を表示し、95 % 未満なら警告します（0.3.7）。かさ高い分子は、密度を合わせるのに NPT が必要なことがあります。溶媒の原子間は 1.6 Å まで近づくので、MD の前に最小化してください。電荷のないイオンは通常の電荷で数え、箱に入らない溶質は断ります（0.3.8）。
- **Cell tools**：中心に移す、折り返す（原子単位・分子単位）、切れた分子をつなぐ、スーパーセル、セルの拡大縮小（セルだけ、全原子、剛体の分子）、等価な直方晶セルへの変換。セルは 3D 表示に箱として描きます。

![Packing methanol and water](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_md_system_builder/main/docs/images/pack.png)

-----

## 4. 出力

結果は現在の分子を **1 回の元に戻す操作** で置き換えます。PDB の残基情報を持つので、後のプラグインで同一の分子を数えられます。**Write a file and open it** をオンにした場合、またはサイズの上限（既定 50,000 原子）を超える場合は、PDB（`CRYST1` 付き）、GRO、拡張 XYZ に書き出して File ▸ Open で開き、Large System Viewer が表示します。時間のかかる処理はバックグラウンドで実行し、進捗バーと **Cancel** があります。

セルは `moleditpy_cell` プロパティ（`{"lattice": [[...],[...],[...]], "origin": [...], "pbc": [...]}`、Å）に保持します。MoleditPy は元に戻す操作とプロジェクト保存で分子プロパティを落とすため、プラグインが元に戻す各状態にセルを記録し、プロジェクトにもセルを保存します。`moleditpy_cell` の記録は正しい場合にだけ使います：有限で縮退していない 3×3 の格子、`pbc` があればちょうど3つの真偽値（省略時は全方向周期）、`origin` があれば3つの有限値。形式が崩れた記録は推測で補わずに無視します（以前は不正な `pbc` を全方向周期として読んでいました）。

-----

## 5. 典型的なワークフロー

1. 溶質を描くか開いて、水素を明示して 3D に変換する。タンパク質なら PDB ファイルを開いて **Prepare Protein** を押す。
2. **Solvate**（混合物なら **Pack**）し、Large System Viewer で箱を確認する。
3. [Force Field Builder](./Plugin-Force-Field-Builder-JP) で力場を付け、`system.mdff.json` を保存する。
4. GROMACS、LAMMPS、OpenMM のジェネレーターで入力を書き出して実行し、[Trajectory Analysis](./Plugin-Trajectory-Analysis-JP) で軌跡を解析する。

-----

## 6. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Force Field Builder](./Plugin-Force-Field-Builder-JP)、[Large System Viewer](./Plugin-Large-System-Viewer-JP)、[Trajectory Analysis](./Plugin-Trajectory-Analysis-JP)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP)

-----

*このページは **MD System Builder v0.3.8** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
