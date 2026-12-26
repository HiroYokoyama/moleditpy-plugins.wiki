# Plugin: Molden Analyzer（日本語）

**Molden Analyzer** は Molden ファイル（`.molden`、`.molden.input`、`.mold`、`.molf`）を読み、MoleditPy のウィンドウの横に表示します。分子軌道は等値面で、基準振動は矢印とアニメーションで、構造最適化はステップごとの構造で見られます。Molden ファイルは ORCA（`orca_2mkl name -molden`）、Psi4、PySCF、Molpro、xtb、Turbomole など多くのプログラムが書くので、それらを1つのビューアーで扱えます。[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) を元に作られ、軌道計算エンジンと解析ウィンドウを共有しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_molden_analyzer`](https://github.com/HiroYokoyama/moleditpy_molden_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.molden` / `.molden.input` / `.mold` / `.molf` のファイルオープナー（ドラッグ＆ドロップまたは `File ▸ Import`）+ `Extensions ▸ Molden Analyzer` |
| 追加の依存関係 | なし（RDKit、matplotlib、Pillow は MoleditPy の環境のもの） |

プラグインの一覧は [Official Plugins](./Official-Plugins-JP) を参照してください。

![Molden Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/mo.png)

-----

## 1. 読み取る内容

| セクション | 用途 |
| :--- | :--- |
| `[Atoms]`（Angs または AU） | 3D ビューの構造 |
| `[Pseudo]` | 内殻ポテンシャルを使ったときの有効核電荷（ESP 用） |
| `[GTO]`、`[5D]`、`[5D7F]`、`[5D10F]`、`[7F]`、`[9G]`、`[11H]`、`[13I]` | 基底関数（球面 `s`〜`i` またはデカルト `s`〜`g`） |
| `[MO]` | 軌道一覧、エネルギー準位図、キューブの生成と等値面、電子密度と ESP |
| `[FREQ]`、`[FR-COORD]`、`[FR-NORM-COORD]`、`[INT]` | 基準振動と IR スペクトル |
| `[GEOCONV]`、`[GEOMETRIES]`（XYZ） | 最適化のステップとエネルギー変化 |

軌道は、ファイル内の基底関数と係数から計算します。`orca_2mkl`、Turbomole、CFOUR、Psi4 などの書き出し側の流儀の違いは、自動で扱います。

Molden ファイルには電荷も多重度も記録されておらず、プラグインはこれらを推測しません。どちらも不明と表示し、推測した電荷で結合次数を割り当てることもしません。

-----

## 2. ウィンドウ

- **MO Analysis**：軌道一覧とエネルギー準位図。等値面は MoleditPy の 3D ビューに描きます。MO プリセットには、グリッドの解像度と境界の余白も保存されます。
- **Density / ESP**：電子密度、スピン密度、または密度の等値面に色で示した静電ポテンシャル（下記）。
- **Frequencies**：IR 強度付きの基準振動、変位の矢印とアニメーション。
- **Geometry Steps**：最適化全体のエネルギー変化と、各ステップの構造。

![Frequencies](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/freq.png)

### Density / ESP

![Density / ESP](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/density.png)

- 電子密度は、ファイル内の軌道を占有数で重み付けして足したものです。占有軌道がそろっていないファイルや、占有数のないファイルでは計算しません。
- スピン密度には、アルファとベータの軌道が別々に必要です。
- ESP には有効核電荷が必要です。内殻ポテンシャルを使った計算では、`[Pseudo]`（`orca_2mkl`）または `[Atoms]`（PySCF）から読みます。内殻電子が含まれず、その数がファイルに書かれていないときは、ESP を計算しません。電子密度は描けます。
- ESP と一緒に表示する分子の電荷は、核電荷と占有数から求めたものです。計算した電荷と同じか確認してください。

-----

## 3. コマンドライン

```bash
moleditpy -r molden_analyzer parse file.molden          # 要約
moleditpy -r molden_analyzer parse file.molden --json   # 読み取ったデータ
moleditpy -r molden_analyzer xyz file.molden --all      # すべての構造ステップ
```

-----

## 4. 関連ページ

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)、[Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP)、[GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)

-----

*このページは **Molden Analyzer v1.3.0** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
