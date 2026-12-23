# Plugin: Dalton Input Generator（日本語）

**Dalton Input Generator** は、[Dalton](https://gitlab.com/dalton/dalton) の計算に必要な2つのファイルを、同じ基本名で書き出します：`name.dal`（キーワードファイル）と `name.mol`（基底関数のヘッダーと、元素ごとにまとめた Å 単位の構造）。どちらもプレビューできます。

> [!WARNING]
> **v0.1.3 以前をお使いの方は v0.1.4 へ更新してください。** 以前のバージョンは、XYZ Editor のゴースト原子（`H:`、`H-Bq`、`Bq`）を、警告なしに核と電子を持つ実在の原子として書き出していました。その方法で行ったカウンターポイズ計算と NICS 計算はやり直してください。
>
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンでは、PCM 溶媒中の励起エネルギーが平衡応答で計算されていたため、垂直励起はやり直してください。また、分子を編集する間に開いたままのウィンドウは古い構造を保存していました。該当する入力を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_dalton_input_generator`](https://github.com/HiroYokoyama/moleditpy_dalton_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Dalton Input (.dal/.mol)...` |
| 追加の依存関係 | なし（Dalton は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **手法**：HF、DFT、MP2、結合クラスター（CC2、CCSD、CCSD(T)）。
- **DFT 汎関数**（Dalton の綴り）：B3LYP、B3LYPg、B3P86、BLYP、BP86、BPW91、PBE、PBE0、CAMB3LYP、KT1〜KT3、OLYP。
- **基底関数**（Dalton のライブラリ）：Pople 系、cc-pVXZ、cc-pCVXZ、aug-cc-pVXZ、Ahlrichs 系、Sadlej-pVTZ。
- **ジョブ**：一点計算、構造最適化（`.OPTIMIZE`）、振動数（`.VIBANA`）、最適化＋振動数。振動数は、溶媒なしの閉殻の HF と DFT（CAMB3LYP を除く）だけです。それ以外では Dalton に解析的 Hessian がありません（0.1.3）。
- **物性**（HF/DFT）：NMR 遮蔽、スピン－スピン結合、磁化率、分極率、四極子モーメント、核四極子結合、双極子勾配。
- **励起エネルギー**（線形応答、一重項または三重項）、**PCM 溶媒**（18種または任意の溶媒）、`.DIRECT` と `.PARALLEL`。任意の溶媒には、誘電率・光学誘電率・溶媒半径の 3 つが必要です（0.1.3）。
- 電荷は `.mol` に、多重度は `*SCF INPUT` に書き、電子数を確認します。Dalton が対応しない組み合わせ（CC と PCM、MP2 と物性など）は理由を示して書き出しません。電荷と多重度は分子から取ります。ラジカルと三重項は高スピンの制限開殻 HF・DFT として書き、MP2 と CC は受け付けません（0.1.2）。0.1.2 より前のバージョンでは、MoleditPy からファイルを書き出せませんでした。XYZ Editor のゴースト原子は書き出せません。その旨を表示し、保存しません（0.1.4）。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか作り、`File ▸ Export ▸ Dalton Input (.dal/.mol)...` を開きます。
2. 手法、汎関数または CC モデル、基底関数、ジョブを選び、電荷・多重度と、必要なら物性・溶媒・励起を設定します。
3. **Save Input...** で `name.dal` と `name.mol` を並べて書きます。`dalton name` で実行します。既存のファイルを置き換える前に確認します（0.1.3）。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **Dalton Input Generator v0.1.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
