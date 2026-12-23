# Plugin: Force Field Builder（日本語）

**Force Field Builder** は、現在の構造に分子力学の力場パラメータを割り当て、MD 用に書き出します。出力は GROMACS の `.top`/`.itp`、OpenMM ForceField XML、LAMMPS データ、そして MoleditPy の MD 入力ジェネレーターが読む中立形式 `moleditpy-mdff` JSON です。標準の使い方では MoleditPy 以外に何も要りません。同梱の **OpenFF Sage 2.3.0** を内蔵の SMIRNOFF エンジンで適用し、タンパク質には同梱の **Amber ff14SB** を残基ごとに適用します。

> [!WARNING]
> **v0.2.8 以前をお使いの方は v0.2.9 へ更新してください。** 以前のバージョンでは、誤ったパラメータがそのまま書き出されることがありました。1 分子分として読み込んだ電荷は、原子の並びが違う同じ分子で別の原子に付き、Ca2+、Zn2+、Fe3+ などのイオンと一部の金属結合はパラメータがゼロのまま保存され、開殻の Gaussian ジョブの NPA 電荷は β スピンの表から読まれ、**File ▸ New** の後の分子に前のプロジェクトのパラメータが付くことがありました。該当する系は割り当てと保存をやり直してください。
>
> **v0.2.7 以前をお使いの方は v0.2.8 へ更新してください。** 以前のバージョンでは、複数分子の系全体の電荷を読み込んだ後に、原子を分子ごとに並べ替えると、エラーなしで電荷が別の原子に付いていました。該当するパラメータは作り直してください。1 分子ごとに読み込んだ電荷には影響ありません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_force_field_builder`](https://github.com/HiroYokoyama/moleditpy_force_field_builder) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later。同梱の Sage は CC-BY-4.0、ff14SB のパラメータはパブリックドメイン |
| メニュー位置 | `MD ▸ Force Field Builder...` |
| 追加の依存関係 | なし。任意で `openff-toolkit`、`openff-nagl`、`openmmforcefields`、`acpype`、AmberTools、`xtb` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を、MD 計算の流れ全体については [MD System Builder](./Plugin-MD-System-Builder-JP) を参照してください。

![Aspirin, three TIP3P waters and NaCl: molecule types and per-atom parameters](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_force_field_builder/main/docs/images/dialog_atoms.png)

-----

## 1. 力場

- **OpenFF Sage 2.3.0**（追加パッケージ不要）：結合、角度、proper・improper ねじれ、van der Waals パラメータを SMIRNOFF の `.offxml` から取り、RDKit の SMARTS で照合します（MDL 芳香族性、最後に一致したものを採用。OpenFF toolkit と同じ）。`openff-toolkit` があれば項ごとに toolkit の結果と比べ、違いを Warnings に表示します。
- **タンパク質用の Amber ff14SB**（0.2.0）：標準アミノ酸残基でできた分子は、ff14SB の残基テンプレートからパラメータを付けます。N 末端・C 末端の形、HIE / HID / HIP、ASH、GLH、LYN、CYX / CYM、ACE / NME キャップを含みます。テンプレートは結合グラフで照合するので水素の名前は関係なく、プロトン化状態はある水素から読み取ります。[タンパク質](#3-タンパク質) を参照してください。
- **GAFF / GAFF2**（`acpype` 経由の antechamber）と、**GAFF 2.11**（`openmmforcefields` 経由）。それぞれインストールされている場合。
- **水とイオン**は表から：TIP3P、SPC/E、OPC3 の水。単原子イオンは Sage のライブラリ電荷と Lennard-Jones パラメータ。

同一の分子（同じグラフと原子順）は 1 つの分子タイプを共有し、個数を数えます。MoleditPy の 3D 変換はすべての水素を重原子の後ろに置くため、複数分子の系では分子が混ざります。プラグインはパラメータを付ける前に、原子を分子ごとに並べ替えるよう提案します（元に戻せます）。並べ替えの前に読み込んだ電荷は、原子と一緒に移動します（0.2.8）。

-----

## 2. 電荷

- 力場自身の方式：Sage では `openff-nagl` があれば OpenFF NAGL の AM1-BCC、なければ AmberTools `sqm` の AM1-BCC。
- Gasteiger、MMFF94、GFN2-xTB（`xtb`）。
- **量子化学の結果から読み込み**：ORCA、Gaussian、Q-Chem、Psi4、xtb の出力、PySCF Calculator の JSON、xtb `--json`、mol2、単純なリスト。複数の電荷セット（RESP、CHELPG / Merz-Kollman ESP、MBIS、CM5、Hirshfeld、NPA、Loewdin、APT、Mulliken）を含むファイルでは、どれを使うか尋ねます。ESP フィットの電荷を先に示します。
- **AmberTools による RESP**：`Pop=MK IOp(6/33=2)` で計算した Gaussian のジョブは、AmberTools が `PATH` にあれば antechamber で 2 段階の RESP フィットを行います。
- 電荷ファイルは 1 分子分だけでも構いません。原子数と元素の並びが同じすべての分子に同じ電荷を割り当てます（単独で計算した配位子を溶媒和した場合など）。原子の並びが違う同じ分子には結合をたどって割り当て、異性体には位置の順に割り当てて警告します（0.2.9）。
- 読み込んだ電荷と xTB の電荷は、対称に等価な原子で平均します（総電荷は保ちます）。オフにもできます。

力場自身の方式でない電荷は、表と出力に `[not FF scheme]` と表示します。

-----

## 3. タンパク質

タンパク質は、水やイオンと一緒に 1 回でパラメータを付けられます。

1. PDB ファイルを開き、[MD System Builder](./Plugin-MD-System-Builder-JP) の **Protein** タブで準備します。pH 7 の水素、ジスルフィド結合、欠けた重原子を加え、形式電荷を設定します。すべての水素と S-S 結合（`CONECT`）を含む PDB ファイルはそのまま使えます。
2. 溶媒和してから **Assign Parameters** を押します。

アミノ酸残基のつながりはそれぞれ `PROTEIN` という名前の分子タイプになり、電荷は ff14SB 自身のものです。ダイアログで選んだ電荷の方式はほかの分子に適用します。PDB の原子名は保たれ、分子タイプの `force_field` は `Amber ff14SB (proteins)` になります（[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP) はこのタイプを OpenMM の `amber14-all.xml` に任せます）。同じ系の配位子、水、イオンには通常どおり Sage と水モデルを使います。硫黄に水素もジスルフィド結合もないシステインは、推測せずにエラーにします。

ff14SB には CMAP も仮想サイトもないので、どの出力形式でも完全です。AmberTools 25 と照合済みです。crambin と protein G（2IGD）では、このプラグインのトポロジーと tleap + ParmEd のトポロジーで GROMACS を実行したエネルギーが、すべての項で 0.003 kJ/mol 以内で一致し、テスト用ペプチドではすべてのエネルギー項が sander と 0.002 kcal/mol 以内で一致しました。対象は標準残基だけで、修飾残基、核酸、金属中心は扱いません。

-----

## 4. 編集と確認

- MoleditPy の 3D 表示で、原子を電荷で色分けしたり、電荷や原子タイプのラベルを表示したりできます。
- 電荷、sigma、epsilon（原子タイプ全体に適用）と、すべての結合・角度・ねじれの値を表で編集できます。編集は Warnings に手作業として記録します。
- Sage に該当がない項は UFF 由来の値で補い、一覧にします。足りない proper ねじれも報告します。
- 設定と割り当てた（編集した）パラメータは MoleditPy のプロジェクトに保存します。使えるパラメータのない原子や結合があるとき、または **Assign Parameters** の後に設定を変えたときは、ファイルを書き出す前に確認します（0.2.9）。

![Colour by charge with charge labels](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_force_field_builder/main/docs/images/view3d_charges.png)

-----

## 5. 出力形式

- **moleditpy-mdff JSON**（`*.mdff.json`）：[GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP) に渡すファイルです。単位は GROMACS（nm、kJ/mol、度、e、amu）。原子・結合・角度・ねじれ・拘束・SETTLE を持つ `molecule_types` と、それを分子の原子に割り当てる `system` リストからなります。詳しい仕様はリポジトリの README にあります。
- **GROMACS**：`[ atomtypes ]` と `[ molecules ]` を含む `topol.top` と、分子タイプごとの `.itp`。
- **OpenMM ForceField XML**：原子ごとに 1 つの原子タイプを持たせるので、結合項はすべて正確です。
- **LAMMPS データ**：`units real`、`atom_style full`、調和型の結合と角度、ねじれは `dihedral_style fourier`。

-----

## 6. 典型的なワークフロー

1. 系を作るか開いて 3D に変換する（水素は明示）。タンパク質は先に MD System Builder で準備する。
2. `MD ▸ Force Field Builder...` を開き、力場、電荷の方式、水モデルを選んで **Assign Parameters** を押す。
3. 分子タイプ、原子ごとの表、Warnings タブを確認し、必要なら値を編集する。
4. MDFF JSON を保存して MD 入力ジェネレーターで読み込むか、GROMACS、OpenMM XML、LAMMPS のファイルを直接保存する。

-----

## 利用上の注意

OPC は仮想サイトを持つ 4 点モデルで、mdff 形式のバージョン 1 では表せないため、3 点の OPC3 を代わりに用意しています。Sage は水素への結合を拘束してフィットされているので、本計算では「Mark bonds to hydrogen as constraints」をオンのままにしてください。仮想サイト、分極力場、CMAP、Urey-Bradley 項には対応していないため、CMAP を持つタンパク質力場（ff19SB、CHARMM36m）は提供していません。

-----

## 7. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [MD System Builder](./Plugin-MD-System-Builder-JP)
- [GROMACS Input Generator](./Plugin-GROMACS-Input-Generator-JP)、[LAMMPS Input Generator](./Plugin-LAMMPS-Input-Generator-JP)、[OpenMM Script Generator](./Plugin-OpenMM-Script-Generator-JP)

-----

*このページは **Force Field Builder v0.2.9** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
