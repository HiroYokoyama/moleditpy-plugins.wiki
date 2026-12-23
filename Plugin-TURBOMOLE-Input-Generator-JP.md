# Plugin: TURBOMOLE Input Generator（日本語）

**TURBOMOLE Input Generator** は、エディタの分子から [TURBOMOLE](https://www.turbomole.org/) のジョブディレクトリを構成する `coord` と `control` を書き出します。保存前に両方をプレビューできます。

> [!WARNING]
> **v0.1.3 以前をお使いの方は v0.1.4 へ更新してください。** 以前のバージョンでは、RI-MP2 と CC2 の振動数で表示されるコマンドが Hartree-Fock の振動数を計算し、開殻の TDDFT は閉殻用のキーワードで書かれ、XYZ Editor のゴースト原子は実際の原子として書き出されていました。該当するジョブはやり直してください。
>
> **v0.1.2 以前をお使いの方は v0.1.3 へ更新してください。** 以前のバージョンでは、エラーなしで誤った結果になっていました。ricc2 のモデル（RI-MP2、CC2、ADC(2)、CCS、CIS、CIS(D)）を使うジョブが既定で B3LYP の軌道を使うこと、RI-MP2 と CC2 の構造最適化で表示されるコマンド（オプションなしの `jobex`）が SCF レベルで最適化することです。DFT の手法のまま書いた ricc2 のジョブと、オプションなしの `jobex` で行った最適化はやり直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_turbomole_input_generator`](https://github.com/HiroYokoyama/moleditpy_turbomole_input_generator) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ TURBOMOLE Input...` |
| 追加の依存関係 | なし（TURBOMOLE は入力の実行にだけ必要） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 書き出す内容

- **手法**：HF（`$dft` グループなし）と DFT — SVWN、BLYP、BP86、B3LYP、BHLYP、PBE、PBE0、TPSS、TPSSh（B3LYP/SVWN の `_Gaussian` 版を含む）。
- **基底関数**：def2 系（SV(P)〜QZVPP）と、従来の def- 系・接頭辞なしの系。
- **ジョブ**：一点計算、構造最適化、振動数。
- **分散補正**：DFT-D3（zero、BJ、BJ＋三体）と DFT-D4。**RI**：`$rij`、`$ricore`、`jbas`、MARI-J。
- **電子相関と励起状態**：`$ricc2` による RI-MP2、CC2、ADC(2)、CCS、CIS、CIS(D)（SCS/SOS、`$freeze`、`$maxcor`、`$excitations`）、escf による TDDFT（RPA または TDA）。`$ricc2` のモデルは常に Hartree-Fock を参照にします（0.1.3）。
- **開殻、SCF のダンピング、COSMO**（誘電率の指定や COSMO-RS 用の出力も可）、電子密度解析、グリッド・キューブ出力。
- ricc2 と escf の前には、マニュアルの推奨どおり SCF の密度収束を自動で厳しくします。

プログラムの公式マニュアルで確認したキーワードだけを書き出します。確認したキーワードとその出典、意図的に除外したものはリポジトリの `design.md` にあります。

`coord` はボーア単位なので、オングストロームから変換します。このバージョンは実際の TURBOMOLE で実行して確かめていません。最初の計算では、出力の結合長をエディタと比べてから使ってください。Kr より重い元素では def2 基底が ECP を使うので、`$closed shells` の占有を確認してください。

-----

## 2. 典型的なワークフロー

1. 分子を読み込むか描き、`File ▸ Export ▸ TURBOMOLE Input...` を開きます。
2. 手法・基底関数・ジョブを選び、`control` と `coord` のプレビューを確認します。
3. ジョブディレクトリを保存します。ジョブの種類は実行するプログラムで決まります：一点計算は `dscf` または `ridft`、最適化は `jobex`（`-ri`）、振動数は `aoforce`、SCF のあとに `ricc2` や `escf`。RI-MP2 と CC2 の構造最適化には `jobex -level cc2` が必要です。RI-MP2 と CC2 の振動数には `ricc2` と、続けて `NumForce -central -level cc2` が必要です（コマンドはウィンドウに表示されます）。既存の `control` や `coord` を置き換える前には確認します（0.1.4）。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Job Manager](./Plugin-Job-Manager-JP) — 保存した入力をクラスタや Job Server に投入

-----

*このページは **TURBOMOLE Input Generator v0.1.4** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
