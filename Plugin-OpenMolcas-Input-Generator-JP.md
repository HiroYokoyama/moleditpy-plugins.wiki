# Plugin: OpenMolcas Input Generator（日本語）

**OpenMolcas Input Generator** は、エディタの分子から [OpenMolcas](https://gitlab.com/Molcas/OpenMolcas) の `.input` ファイルを1つ書き出します。保存前にプレビューでき、設定はプロジェクトと一緒に保存されます。

> [!WARNING]
> **v0.1.4 以前をお使いの方は v0.1.5 へ更新してください。** 以前のバージョンは、XYZ Editor のゴースト原子（`H:`、`H-Bq`、`Bq`）を、警告なしに核と電子を持つ実在の原子として書き出していました。その方法で行ったカウンターポイズ計算と NICS 計算はやり直してください。
>
> **v0.1.3 以前をお使いの方は v0.1.4 へ更新してください。** 以前のバージョンでは、凍結軌道を 0 にした MP2 も凍結内殻で計算され、分子を編集する間に開いたままのウィンドウは古い構造を保存し、コマンドラインでは原子数の合わない XYZ ファイルを誤って読んでいました。PCM 溶媒中の HF と RASSCF の振動数は OpenMolcas 自体で誤った値になる（23.10 で確認）ため、書き出さなくなりました。該当する結果は確認するか、やり直してください。
>
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンの入力は、原子数の次のコメント行がなく、OpenMolcas で読めませんでした。この行を手で加えて使った方は、イオンと開殻種の電荷・多重度（分子ではなく前回の設定が使われていました）、開殻の MP2 の結果すべて、CI ルートが複数ある構造最適化と振動数計算（最も高いルートを追っていました）を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_openmolcas_input_generator`](https://github.com/HiroYokoyama/moleditpy_openmolcas_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ OpenMolcas Input (.input)...` |
| 追加の依存関係 | なし（OpenMolcas は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

| ジョブ | モジュール |
| :--- | :--- |
| 一点計算 | `&GATEWAY` → `&SEWARD` → `&SCF` / `&RASSCF`（MP2 は `&MBPT2`、RASSCF のあとに `&CASPT2` / `&RASSI`） |
| 構造最適化 | `&GATEWAY` のあと、`&SEWARD` → 波動関数 → `&SLAPAF` の `>>> Do While` ループ |
| 振動数 | 一点計算のあと `&MCKINLEY` |

- 座標は `&GATEWAY` に直接書き、対称性は C1。基底関数は ANO-RCC、ANO-S、ANO-L、ANO-R1、cc-pVXZ、aug-cc-pVXZ、Pople 系のプリセット（自由入力も可）。
- ネイティブの KSDFT 汎関数（B3LYP、PBE、PBE0、M06 系など）による DFT。開殻は UHF ＋ ZSpin。RICD（コレスキー分解）も選べます。
- PCM 溶媒（マニュアルの21種）、凍結内殻付きの MP2。開殻の MP2 は受け付けません。**Root to optimize** で、構造最適化と振動数計算が追う CI ルートを選びます（既定は最も低いルート。0.1.3）。**MP2: correlate all electrons** で凍結内殻を外せます（0.1.4）。
- CASSCF/RASSCF の活性空間と状態平均、IPEA・虚数シフト付きの単一状態または MS-CASPT2、スピン軌道 RASSI、`&SLAPAF` による遷移状態探索。`FindTS` は、プラグインが書き出さない拘束条件を必要とするため、0.1.5 で外しました。XYZ Editor のゴースト原子は書き出せません。その旨を表示し、保存しません（0.1.5）。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ OpenMolcas Input (.input)...` を開きます。座標と形式電荷は分子から取ります。その後の分子の編集にも追従します。手で直した座標は **Reload from editor** を押すまで残ります（0.1.4）。
2. ジョブと手法を選びます。プレビューはその都度更新されます。
3. 保存します（既定は `molcas.input`）。端末からは `moleditpy -r openmolcas_input_generator generate water.xyz --method DFT --job OPT` でも書き出せます。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **OpenMolcas Input Generator v0.1.5** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
