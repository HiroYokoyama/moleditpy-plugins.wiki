# プラグイン: PySCF Input Generator

**PySCF Input Generator** は、MoleditPy の分子構造から量子化学計算フレームワーク [PySCF](https://pyscf.org/) 向けの自己完結型 Python 実行スクリプト（`.py`）を出力するプラグインです。Hartree-Fock、DFT、ポスト HF の計算に対応します。計算は実行しません。PySCF をインストールした環境（クラスタなど）でスクリプトを実行してください。MoleditPy 内で PySCF を実行するには [PySCF Calculator](./Plugin-PySCF-Calculator-JP) を使います。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/PySCF_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ PySCF Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 設定

- **Category**：Hartree-Fock、DFT、Post-HF（MP2、CCSD、CCSD(T)）。
- **Functional (DFT)**：B3LYP、PBE、BP86、BLYP、PW91、PBE0、B3PW91、HSE06、TPSS、TPSSh、SCAN、r2SCAN、M06-L、M06、M06-2X、M11、ωB97X-V、ωB97M-V、CAM-B3LYP、LRC-ωPBE、LRC-ωPBEh、LDA、SVWN。
- **Reference**：Hartree-Fock とポスト HF では RHF、UHF、ROHF。DFT では RKS、UKS、ROKS。開殻の場合、RHF と RKS は UHF と UKS として書きます。
- **Basis Set**：Pople 系、cc-pVXZ、aug-cc-pVXZ、def2、ma-def2、LANL2DZ。def2 基底では Kr より重い元素に、LANL2DZ では Ne より重い元素に ECP を書きます。
- **電荷と多重度**は分子から取ります。**Use Symmetry** は既定でオフです。
- **計算オプション**：メモリ（MB、既定 4000）、スレッド数（0 で自動）、SCF の反復回数、DFT のグリッドレベル、SCF の収束閾値。
- **Solvent (ddCOSMO)**：水、エタノール、メタノール、アセトン、THF、クロロホルム、ジクロロメタン、トルエン、ベンゼン。
- **Dispersion**：D3(BJ)、D3(zero)、D4。HF と DFT だけで使え、VV10 汎関数（ωB97X-V、ωB97M-V）には付けられません。スクリプトの実行に `pyscf-dispersion` が必要です。

スクリプトは、スクリプトと同じ名前のチェックポイントファイルを書きます。SCF や CCSD が収束しない場合はエラーで止まります。SCF、MP2、CCSD のエネルギーは PySCF が実行中に表示し、CCSD(T) の補正と全エネルギーはスクリプトが表示します。構造最適化には対応していません。

-----

## 2. プレビュー、プリセット、保存

- プレビューは編集できる Python コードです。設定を変えるか **Reset/Refresh Preview** を押すと作り直されるので、手での編集は最後にしてください。
- **Save New...** で手法、基底、計算オプションに名前を付けて保存し、**Delete** で削除します。ダイアログを開いたときにプリセットは適用されません。
- **Save Python Script...** の既定名は `<開いているファイル名>_pyscf.py`、または `pyscf_job.py` です。
- [Job Manager](./Plugin-Job-Manager-JP) があれば、**Submit to Cluster...** で必要に応じて保存し、Job Manager に渡してダイアログを閉じます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PySCF Calculator](./Plugin-PySCF-Calculator-JP) — MoleditPy 内で PySCF 計算を直接実行・可視化
- [プラグイン: Psi4 Input Generator](./Plugin-Psi4-Input-Generator-JP) — Psi4 入力生成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — 生成した PySCF スクリプトのクラスタ投入管理

-----

*このページは **PySCF Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
