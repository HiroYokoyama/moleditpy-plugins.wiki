# Plugin: GAMESS Input Generator Pro（日本語）

**GAMESS Input Generator Pro** は、画面の分子から GAMESS (US) の入力ファイルを書き出し、読み戻すこともできます。手法・基底・ジョブ・物性のグループビルダー、編集できるライブプレビュー、プリセット、GAMESS が受け付けない入力への警告を備えます。各機能を裏付ける入力は GAMESS 2024 R2 で実行済みです。

このプラグインは独立したプロジェクトで、アイオワ州立大学の Gordon グループとの提携や承認はありません。書き出すのはテキストファイルで、実行には GAMESS が必要です。

> [!WARNING]
> **v1.0.2 以前をお使いの方は v1.0.3 へ更新してください。** 以前のバージョンでは、グループビルダーで基底関数だけを変えると、前の基底の `NGAUSS=6 NDFUNC=1` が残りました。`STO` は STO-6G、`N21` は 6-21G として書かれ、相関整合系や PCseg には余分な `NDFUNC=1` が付いていました。また、**Apply** は、読み込んだ入力の触っていないオプションも消していました。このように作った入力を確認してください。
>
> **v1.0.1 以前をお使いの方は v1.0.2 へ更新してください。** ウィンドウを開いたまま分子を変更すると、変更前の座標・原子・電荷で保存・投入されることがありました。該当する入力は確認して作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gamess_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Export ▸ GAMESS Input...` + `File ▸ Import ▸ GAMESS Input...` + `.inp` のオープナー |
| 追加の依存関係 | なし |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。廃止された旧 GAMESS Input Generator を置き換えます。

![Main window](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gamess_input_generator_pro/main/img/main.png)

-----

## 1. 機能

- **グループビルダー**：手法、基底、ジョブ、物性のタブ。既存のグループを読み取り、選んだところだけを変え、操作項目のないキーワードはすべて残します。
- **RUNTYP**：`ENERGY`、`GRADIENT`、`OPTIMIZE`、`HESSIAN`、`SADPOINT`、`NMR`、`RAMAN`。
- **手法**：RHF、UHF、ROHF。D3 または D3(BJ) 付きの 27 の DFT 汎関数。MP2。LCCD から CR-CC(Q) までの結合クラスター。TD-DFT。
- **基底関数**：組み込みの 34 セット。必要なもの（相関整合系、PCseg、Sapporo、KTZV）には `ISPHER=1` を加えます。別のセットを選ぶと、`NGAUSS` と、追加した分極・分散関数の項目も合わせて変わります（1.0.3）。
- **溶媒**：17 の名前付き溶媒の PCM と SMD。
- **座標**：C1 のデカルト座標、Z-matrix、変数付き Z-matrix。Å または `UNITS=BOHR`。ゴースト原子は負の核電荷でその元素の基底を保ちます。直線の参照やゴーストを含む Z-matrix はデカルト座標に戻し、その旨を表示します。
- **メモリ**：`MWORDS` と `MEMDDI`。GB での大きさを横に表示します。
- **追加のグループ**：punch ファイルの `$HESS`、`$DIPDR`、`$VEC` をそのまま入れるので、Raman、読み込んだ Hessian、`MOREAD` が使えます。
- **ライブプレビュー**は編集でき、**Recover Conditions from Text** で編集した・読み込んだ入力を操作項目に戻します。分子の変更に追従し、保存と投入の前に分子を読み直します（1.0.2）。手で編集したテキストは保たれます。
- **読み込み**：File ▸ Import、File ▸ Open、ドロップ。`.inp` は ORCA の拡張子でもあるので、まずファイルのグループを確認し、それ以外はそれを扱うプラグインに渡します。未保存の変更があるプロジェクトの分子を置き換える前に確認し、元に戻すこともできます（1.0.3）。
- **プリセット**、RUNTYP によるファイル名の自動接尾辞、セッションの保存、[Job Manager](./Plugin-Job-Manager-JP) があるときの **Submit to Cluster**。

-----

## 2. GAMESS が受け付けず、ウィンドウが警告する入力

| 入力 | GAMESS 2024 R2 の出力 |
| :--- | :--- |
| `MULT` が 1 より大きい `SCFTYP=RHF` | `SCFTYP=RHF MUST HAVE MULT=1` |
| 多重度と両立しない電子数 | `CHECK YOUR INPUT CHARGE AND MULTIPLICITY` |
| `MEMDDI=0` の `CCSD`・`CCSD(T)` | `INSUFFICIENT DISTRIBUTED MEMORY` |
| 並列で実行するそれ以外の `CCTYP` | `ONLY CCTYP=CCSD OR CCTYP=CCSD(T) CAN RUN IN PARALLEL` |
| `DFTTYP`、`MPLEVL`、`CCTYP` の 2 つ以上 | `AT MOST ONE CORRELATION METHOD` |
| DFT、開殻、`DIRSCF`、複数コアでの `RUNTYP=NMR` | `INCOMPATIBLE OPTION CHOSEN WITH RUNTYP=NMR` |
| `ISPHER=1` のない相関整合系・PCseg の基底 | `PLEASE SET ISPHER=1` |
| `$HESS` も `HESS=CALC` もない `RUNTYP=SADPOINT` | `DID NOT SUPPLY A $HESS GROUP` |
| `$HESS` と `$DIPDR` のない `RUNTYP=RAMAN` | `RAMAN SPECTRUM REQUIRES` |

不対電子を持つ分子を開くか多重度を上げると、RHF は ROHF になります。鞍点計算ではビルダーが `HESS=CALC` を書きます。

-----

## 利用上の注意

- 入力は C1 で書き出し、対称性は探しません。
- マニュアルにない組み合わせ（ROHF での `TDDFT=EXCITE`、UHF での結合クラスター、CCSD と CR-CCL 以外の ROHF 結合クラスター）には注意を表示します。保存はできます（1.0.4）。
- ほかの対称性、`COORD=HINT`、`ZMTMPC`、`PRINAXIS`、`FRAGONLY` を含む入力を読み込むと、テキストとしては編集できますが構造は描きません。
- GAMESS にはスキャンのキーワードがなく、このプラグインには拘束の表もないため、どちらもありません。標準のビルドに NBO がないため、NBO の項目もありません。
- 原子ごとの基底を持つ `$DATA` は読み込めますが、ウィンドウが書くのは `$BASIS` だけです。
- コア数は GAMESS の入力に含まれません。ジョブを実行する側で指定してください。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)、[Job Manager](./Plugin-Job-Manager-JP)

-----

*このページは **GAMESS Input Generator Pro v1.0.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
