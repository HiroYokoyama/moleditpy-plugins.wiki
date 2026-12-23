# プラグイン: Psi4 Input Generator

**Psi4 Input Generator** は、MoleditPy の 3D 分子構造からオープンソース量子化学パッケージ [Psi4](https://psicode.org/) の入力ファイル（`.in`）を作成するプラグインです。主要な計算タスク、密度汎関数、高精度電子相関手法、基底関数設定の直感的な構成を支援します。

> [!WARNING]
> **v2026.11.14 以前をお使いの方は v2026.12.24 へ更新してください。** プリセットに保存した参照状態（ROHF など）が、ダイアログを開いたときや設定を変えたときに UHF へ戻っていました。該当する入力の `reference` の行を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Psi4_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Psi4 Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 計算タスクと手法

- **タスク指示子**:
  - `energy('method')`: 一点エネルギー計算。
  - `optimize('method')`: 分子幾何構造の最適化。
  - `frequency('method')`: 調和振動数解析、赤外線強度、および熱力学諸量の算出。
  - `gradient('method')`: ポテンシャルエネルギー勾配の計算。
- **計算手法**:
  - **Hartree-Fock & DFT**: HF, B3LYP, PBE, PBE0, B97-D, $\omega\mathrm{B97X-D}$, M06-2X, revPBE-D3 など。
  - **ポスト HF 波動関数論**: MP2, SCS-MP2, DF-MP2, CCSD, CCSD(T)。
  - **SAPT（対称性適応摂動論）**: 非共有結合性相互作用のエネルギー分割解析（SAPT0）。
- **参照波動関数**: 分子の開殻状態（スピン多重度）に基づき、`rhf`, `uhf`, `rohf`, `rks`, `uks` を自動設定または手動指定可能。

-----

## 2. 基底関数とリソース割り当て

- **基底関数セット**: Dunning 相関一貫基底系（`cc-pVDZ`, `cc-pVTZ`, `aug-cc-pVDZ`）、Pople 系（`6-31G(d)`, `6-311+G(d,p)`）、Karlsruhe def2 系（`def2-SVP`, `def2-TZVP`）などの主要セットを選択可能。
- **メモリとスレッド**: `memory 8 GB` などのメモリ割り当てディレクティブや並列スレッド数（`set_num_threads(n)`）の直接指定に対応。

-----

## 3. 分子ブロック構文とプリセット機能

- **`molecule {...}` ブロック**: 電荷、スピン多重度、およびオングストローム単位の直交座標を標準構文で整形。
- **`set {...}` ブロック**: `scf_type df`（密度フィッティング）、`guess sad`、`e_convergence 1e-8` などの全体オプションを自動挿入。
- **ユーザープリセット**: よく使う設定の組み合わせをプリセットとして保存・再利用可能。ダイアログを開いたときにプリセットは適用されません。使うものを一覧から選びます（2026.12.24）。
- **リアルタイムプレビュー**: 編集内容が即座に反映されるプレビュー画面。

-----

## 利用上の注意

開殻計算には開殻の参照状態を選びます。HF と電子相関法には HF の参照状態が必要です。出力時に計算法と参照状態の整合性を確認し、選択した保存先を使用します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。入力ファイルを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF 実行スクリプト生成
- [プラグイン: NWChem Input Generator](./Plugin-NWChem-Input-Generator-JP) — NWChem 入力生成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — クラスタへの計算投入管理

-----

*このページは **Psi4 Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
