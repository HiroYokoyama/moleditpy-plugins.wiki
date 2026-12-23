# Plugin: CFOUR Input Generator（日本語）

**CFOUR Input Generator** は、MoleditPy で開いている分子から [CFOUR](https://www.cfour.de/) の入力（`ZMAT`）を書き出し、入力全体をプレビューします。[Job Manager](./Plugin-Job-Manager-JP) があれば **Submit to Cluster...** で保存したファイルを渡せます。

> [!WARNING]
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンでは、分子を編集する間に開いたままのウィンドウは古い構造を保存し、「No molecule is loaded」と表示されたウィンドウは水分子を保存できました。該当する入力の原子を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_cfour_input_generator`](https://github.com/HiroYokoyama/moleditpy_cfour_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ CFOUR Input (ZMAT)...` + `Extensions ▸ CFOUR Input Generator` |
| 追加の依存関係 | なし（CFOUR は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **ジョブ**：一点計算、構造最適化（`GEO_METHOD`、`GEO_CONV`、`GEO_MAXCYC`、`GEO_MAXSTEP`）、調和振動数（`VIB=ANALYTIC`、`EXACT`、または差分オプション付きの `FINDIF`）。
- **手法（`CALC`）**：HF、MP2〜MP4、CCD、CCSD、CCSD(T)、CCSD[T]、CCSDT と CCSDT-n 系、CC2、CC3、QCISD(T)、CID、CISD、LCCD、LCCSD、UCC(4)。
- **基底関数**：Pople 系、Dunning-Huzinaga 系、相関無撞着系（PVXZ、PCVXZ、AUG-PVXZ、D-AUG-PVXZ と cc- の綴り）、ANO 系。`GENBAS` にある別の名前も入力できます（0.1.3）。
- **状態**：電荷と多重度は分子から取ります（開殻は既定で UHF、ROHF も選択可）。`PROPS`、`FROZEN_CORE`、`SYMMETRY`、`SPHERICAL`。
- **収束とリソース**：SCF と CC の収束・反復回数、`LINEQ_CONV`、`ABCDTYPE`、`CC_PROGRAM`、`MEMORY_SIZE`。
- 座標は Å 単位のデカルト座標です。CFOUR はこの形の座標では構造最適化を行えず、振動数計算も動かないことがあります。これらのジョブでは座標の部分を Z-matrix に置き換えてください（ウィンドウにも表示されます）。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

CFOUR のマニュアルでは、デカルト座標の入力は一点計算にしか使えず、構造最適化は `*` 付き変数の Z 行列で説明されています。最適化と振動数のキーワードは公式の一覧に従い、ダイアログにもこの注意を表示します。マニュアルどおりに実行するには、Z 行列の構造と組み合わせてください。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ CFOUR Input (ZMAT)...` を開きます。
2. ジョブ・手法・基底関数を選び、プレビューを確認します。
3. **Save Input...** で保存します（CFOUR の要求どおり既定名は `ZMAT`）。実行には同じディレクトリに基底関数ファイル `GENBAS` も必要です。0.1.2 より前のバージョンの `ZMAT` には原子の一覧を終える空行がなく、CFOUR が停止するはずです。`*CFOUR(` の前に空行を入れるか、書き出し直してください。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **CFOUR Input Generator v0.1.3** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
