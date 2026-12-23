# Plugin: Molpro Input Generator（日本語）

**Molpro Input Generator** は、エディタで開いている分子から [Molpro](https://www.molpro.net/) の入力ファイル（`.com`）を書き出します。Pro ではないほかの入力ジェネレーター（Psi4、NWChem、MOPAC）と同じ作りで、設定のグループ分け、分子から取る電荷と多重度、編集できるプレビュー、プリセット、**Save Input File...** があり、[Job Manager](./Plugin-Job-Manager-JP) があれば **Submit to Cluster...** も使えます。

> [!WARNING]
> **v0.1.3 以前をお使いの方は v0.1.4 へ更新してください。** 以前のバージョンは、XYZ Editor のゴースト原子（`H:`、`H-Bq`、`Bq`）を、警告なしに核と電子を持つ実在の原子として書き出していました。その方法で行ったカウンターポイズ計算と NICS 計算はやり直してください。
>
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンでは、`symmetry,nosym`（既定ではオン）を外して作った対称な分子の CASSCF・MRCI・EOM-CCSD の入力が、すべての軌道と状態を最初の既約表現に入れていました。該当する計算はやり直してください。また、分子を編集する間に開いたままのウィンドウは古い構造を保存していました。該当する入力を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_molpro_input_generator`](https://github.com/HiroYokoyama/moleditpy_molpro_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Molpro Input...` + Plugins menu |
| 追加の依存関係 | なし（Molpro は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **手法**：HF、DFT（Kohn-Sham）、MP2、CCSD、CCSD(T)、MP2-F12、CCSD(T)-F12、基本的な活性空間による CASSCF と MRCI。開殻には開殻用のコマンド `uccsd`、`uccsd(t)`、`uccsd(t)-f12`、`df-rmp2-f12` を書きます（0.1.2）。以前のバージョンの入力は閉殻用のプログラムを指定していたので、書き出し直してください。
- **DFT 汎関数**：B3LYP、B3LYP3、BLYP、BP86、PBE、PBE0、TPSS、TPSSh、M06、M06-2X、M06-L。Molpro の B3LYP は VWN5 を使います。Gaussian の B3LYP と同じ VWN3 の形は B3LYP3 です（0.1.3）。
- **基底関数**：cc-pVXZ、aug-cc-pVXZ、cc-pVXZ-F12、def2（Molpro の短い名前 SV(P)、SVP、TZVP などで書き出し）、Pople 系。
- **ジョブ**：一点計算、構造最適化（`OPTG`）、最適化＋振動数、遷移状態探索、EOM-CCSD の励起。EOM-CCSD は閉殻のみです。
- **オプション**：密度フィッティング（`DF-`）、COSMO（HF/DFT）、Mulliken 電子密度解析、双極子・四極子、`GPRINT`、メモリ、`symmetry,nosym`。XYZ Editor のゴースト原子は書き出せません。その旨を表示し、保存しません（0.1.4）。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ Molpro Input...`（または Plugins メニュー）を開きます。
2. 手法・基底関数・ジョブを選び、必要ならプレビューを直します。手で直した内容は **Reset/Refresh Preview** を押すまで残ります（0.1.3）。
3. **Save Input File...** で保存するか、**Submit to Cluster...** で Job Manager に渡します。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **Molpro Input Generator v0.1.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
