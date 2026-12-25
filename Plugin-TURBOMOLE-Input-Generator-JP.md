# Plugin: TURBOMOLE Input Generator（日本語）

**TURBOMOLE Input Generator** は、エディタの分子から [TURBOMOLE](https://www.turbomole.org/) のジョブディレクトリを構成する `coord` と `control` を書き出します。保存前に両方をプレビューできます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_turbomole_input_generator`](https://github.com/HiroYokoyama/moleditpy_turbomole_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ TURBOMOLE Input...` + Plugins menu |
| 追加の依存関係 | なし（TURBOMOLE は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **手法**：HF（`$dft` グループなし）と DFT — SVWN、BLYP、BP86、B3LYP、BHLYP、PBE、PBE0、TPSS、TPSSh（B3LYP/SVWN の `_Gaussian` 版を含む）。
- **基底関数**：def2 系（SV(P)〜QZVPP）と、従来の def- 系・接頭辞なしの系。
- **ジョブ**：一点計算、構造最適化、振動数。
- **分散補正**：DFT-D3（zero、BJ、BJ＋三体）と DFT-D4。**RI**：`$rij`、`$ricore`、`jbas`、MARI-J。
- **電子相関と励起状態**：`$ricc2` による RI-MP2、CC2、ADC(2)、CCS、CIS、CIS(D)（SCS/SOS、`$freeze`、`$maxcor`、`$excitations`）、escf による TDDFT（RPA または TDA）。`$ricc2` のモデルは常に Hartree-Fock を参照にします。
- **開殻、SCF のダンピング、COSMO**（誘電率の指定や COSMO-RS 用の出力も可）、電子密度解析、グリッド・キューブ出力。
- ricc2 と escf の前には、マニュアルの推奨どおり SCF の密度収束を自動で厳しくします。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

`coord` はボーア単位なので、オングストロームから変換します。このプラグインは実際の TURBOMOLE で実行して確かめていません。最初の計算では、出力の結合長をエディタと比べてから使ってください。Kr より重い元素では def2 基底が ECP を使うので、`$closed shells` の占有を確認してください。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ TURBOMOLE Input...` を開きます。
2. 手法・基底関数・ジョブを選び、`control` と `coord` のプレビューを確認します。
3. **Save Job Directory...** で、選んだフォルダーに `coord` と `control` を書きます。既存のファイルを置き換える前には確認します。
4. ジョブに応じたプログラムを実行します。コマンドはウィンドウに表示されます。

| ジョブ | 実行するもの |
| :--- | :--- |
| 一点計算 | `dscf`（RI では `ridft`） |
| 構造最適化 | `jobex`（RI では `jobex -ri`） |
| 振動数 | SCF のあと `aoforce` |
| RI-MP2 / CC2 の構造最適化 | `jobex -level cc2` |
| RI-MP2 / CC2 の振動数 | SCF、`ricc2`、続けて `NumForce -central -level cc2` |
| 電子相関・励起状態 | SCF のあと `ricc2` または `escf` |

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **TURBOMOLE Input Generator v0.1.4** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
