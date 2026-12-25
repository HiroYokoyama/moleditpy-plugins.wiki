# Plugin: Q-Chem Input Generator（日本語）

**Q-Chem Input Generator** は、MoleditPy で開いている分子から [Q-Chem](https://www.q-chem.com/) の入力ファイルを書き出し、入力全体をプレビューします。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_qchem_input_generator`](https://github.com/HiroYokoyama/moleditpy_qchem_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Q-Chem Input...` + Plugins menu |
| 追加の依存関係 | なし（Q-Chem は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **ジョブ**：一点計算、構造最適化、振動数、力、遷移状態探索、NMR 化学シフト。Q-Chem には最適化と振動数をまとめたジョブがないので、最適化した構造で別に `FREQ` を実行してください。
- **手法**：HF、よく使う DFT 汎関数（B3LYP、PBE、PBE0、SCAN 系、M06 系、MN15、B97M-V、B97-D、CAM-B3LYP、ωB97 系、LRC-ωPBE など）、MP2、対応する補助基底付きの RI-MP2、CCSD、CCSD(T)、EOM-CCSD、ADC(2)、凍結内殻。**Core electrons** で、Q-Chem の既定（凍結）、凍結、全電子、個数の指定を選びます（0.1.3）。
- **基底関数と ECP**：Pople 系、def2、cc-pVXZ、aug-cc-pVXZ、LANL2DZ、Jensen pcseg、ユーザー定義の `GEN` ブロック。元素に必要な場合は、基底関数に対応する ECP を自動で書きます（0.1.2）。
- **電荷と多重度**は分子から取り、ラジカルも考慮します（三重項の O₂ を一重項として書きません）。開殻には非制限 SCF。XYZ Editor のゴースト原子は書き出せません。その旨を表示し、保存しません（0.1.4）。
- **分散補正** D3、D3(0)、D3(BJ)（すでに分散補正を含む汎関数には付けません）、**溶媒** CPCM、IEFPCM、SMD、**TDDFT/TDA**、Mulliken 電子密度解析、軌道の出力、Molden 形式の出力。PCM 中の TDDFT では光学誘電率も書きます。既定の 1.78 は水の値なので、ほかの溶媒では設定してください（0.1.3）。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ Q-Chem Input...` を開きます。
2. ジョブの設定を選びます。プレビューはその都度更新されます。
3. **Save Input File...** で保存します（開いているファイル名に `.in`）。Q-Chem は商用ソフトウェアのため、書き出した入力は実際の Q-Chem では確かめていません。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **Q-Chem Input Generator v0.1.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
