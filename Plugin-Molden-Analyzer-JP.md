# Plugin: Molden Analyzer（日本語）

> [!WARNING]
> **v0.x をお使いの方は v1.0.0 へ更新してください。** 以前のバージョンには、画面上ではもっともらしい見た目になり目視では気づけない不具合（Wrong results）がありました。`orca_2mkl` 出力での `f`/`g` 球面符号誤り、Turbomole/CFOUR/Psi4 のデカルト規約の不一致、対称性順の `[MO]` における HOMO/LUMO 誤判定、ECP 使用時の元素誤認識などが含まれます。**v1.0.0** へ更新し、旧版で作成した MO キューブや図を確認・再生成してください。現在は自動回帰テストを全機能に追加しています。
>
> **v1.2.0 以前をお使いの方は v1.2.1 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 同じファイル名で再計算した後の軌道キューブ（古い軌道が表示される）、球面調和関数を使うのに `[5D]` / `[7F]` / `[9G]` の指定がないファイル（cclib が書くものなど。軌道が崩れる）、読めない `[FREQ]`・`[INT]`・`[GEOMETRIES]` の項目を含むファイル（以降の値が 1 つずれる）。該当する出力は v1.2.1 で開き直し、図とエクスポートを作り直してください。
>
> **v1.2.1 以前をお使いの方は v1.2.2 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: ORCA 以外のプログラムのファイルで、タイトルに「orca」という語がある場合（f〜i 関数の符号が反転する）、新しいファイルの日付が古い、または同じ名前のファイルが 2 つある場合の軌道 cube（別のファイルの軌道が表示される）、`[GTO]` のスケール因子が 1 以外の場合、`[INT]` が `[FREQ]` より短い場合（強度が別のモードに割り当てられる）。該当するファイルは v1.2.2 で開き直し、画像や書き出しを作り直してください。

**Molden Analyzer** は Molden ファイル（`.molden`、`.molden.input`、`.mold`）を読み、MoleditPy のウィンドウの横に表示します。分子軌道は等値面で、基準振動は矢印とアニメーションで、構造最適化はステップごとの構造で見られます。Molden ファイルは ORCA（`orca_2mkl name -molden`）、Psi4、PySCF、Molpro、xtb、Turbomole など多くのプログラムが書くので、それらを1つのビューアーで扱えます。[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) を元に作られ、軌道計算エンジンと解析ウィンドウを共有しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_molden_analyzer`](https://github.com/HiroYokoyama/moleditpy_molden_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.molden` / `.molden.input` / `.mold` のファイルオープナー（ドラッグ＆ドロップまたは `File ▸ Open`）+ `Extensions ▸ Molden Analyzer` |
| 追加の依存関係 | なし（RDKit、matplotlib、Pillow は MoleditPy の環境のもの） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![Molden Analyzer](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/mo.png)

-----

## 1. 読み取る内容

| セクション | 用途 |
| :--- | :--- |
| `[Atoms]`（Angs または AU） | 3D ビューの構造 |
| `[GTO]`、`[5D]`、`[5D7F]`、`[5D10F]`、`[7F]`、`[9G]`、`[11H]`、`[13I]` | 基底関数（球面 `s`〜`i` またはデカルト `s`〜`g`） |
| `[MO]` | 軌道一覧、エネルギー準位図、キューブの生成と等値面 |
| `[FREQ]`、`[FR-COORD]`、`[FR-NORM-COORD]`、`[INT]` | 基準振動と IR スペクトル |
| `[GEOCONV]`、`[GEOMETRIES]`（XYZ） | 最適化のステップとエネルギー変化 |

軌道はファイル内の基底関数と係数から計算します。同じ軌道について ORCA が書いたキューブファイル（制限・非制限、`i` 関数まで）と照合し、キューブの印字精度で一致することを確認しています。1.0.0 では書き出し側の流儀を自動で扱います：規格化した原始関数に対する縮約係数か原始関数のノルムを掛け込んだ係数か（`orca_2mkl` は後者）、`orca_2mkl` が `l=3..6`（`f`〜`i`）成分に使う符号反転、Turbomole・CFOUR・Psi4 のデカルト規格化と順序規約に対応します。対称性順に並んだ `[MO]` の HOMO/LUMO 判定、基準振動での `[FR-COORD]` 優先、ECP 核電荷での元素誤認識も修正しました。

Molden ファイルには電荷も多重度も記録されておらず、プラグインはこれらを推測しません。どちらも不明と表示し、推測した電荷で結合次数を割り当てることもしません。

-----

## 2. ウィンドウ

- **MO Analysis**：軌道一覧とエネルギー準位図。等値面は MoleditPy の 3D ビューに描きます。1.2.0 からは、複数軌道のキューブ生成が基底評価共有＋並列処理と書き出し最適化により約 3〜3.5 倍高速化（出力は完全一致）され、MO プリセットに Grid Resolution と Calc Boundary Margin も保存・復元されます。
- **Frequencies**：IR 強度付きの基準振動、変位の矢印とアニメーション。
- **Geometry steps**：最適化全体のエネルギー変化と、各ステップの構造。

![Frequencies](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_molden_analyzer/main/img/freq.png)

-----

## 3. コマンドライン

```bash
moleditpy -r molden_analyzer parse file.molden          # 要約
moleditpy -r molden_analyzer parse file.molden --json   # 読み取ったデータ
moleditpy -r molden_analyzer xyz file.molden --all      # すべての構造ステップ
```

-----

## 4. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)、[Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP)、[GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)

-----

*このページは **Molden Analyzer v1.2.2** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
