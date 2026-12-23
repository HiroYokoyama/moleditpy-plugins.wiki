# プラグイン: PySCF Input Generator

**PySCF Input Generator** は、MoleditPy の分子構造から量子化学計算フレームワーク [PySCF](https://pyscf.org/) 向けの自己完結型 Python 実行スクリプト（`.py`）を出力するプラグインです。Hartree-Fock、DFT、高精度電子相関手法（MP2, CCSD, CCSD(T)）の設定に対応しています。

> [!WARNING]
> **v2026.11.14 以前をお使いの方は v2026.12.24 へ更新してください。** 汎関数 `lda` は交換項だけで、相関項なしで計算していました。計算し直してください。`6-31g*`、`6-31+g*`、`6-31++g**` は、定義どおり 6 個のデカルト型 d 関数を使うようになり、エネルギーが変わります。以前の値と混ぜて比べないでください。CCSD が収束していなくても CCSD(T) エネルギーが表示されていました。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/PySCF_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ PySCF Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 役割：スクリプト生成とアプリ内実行の違い

- **スタンドアロンな Python スクリプトの出力**: MoleditPy のプロセス内で直接計算を実行する [PySCF Calculator](./Plugin-PySCF-Calculator-JP) プラグインとは異なり、本プラグインは外部の計算サーバーや HPC クラスタ、PySCF がインストールされた Linux 環境へ持ち込んで実行可能な独立した `.py` ファイルを書き出します。
- **ポータブルな実行**: 出力されるスクリプトには、分子構造の直交座標定義、基底関数設定、SCF/DFT オブジェクトの構築、カーネルの実行、およびエネルギー・軌道情報の出力コードが最初からすべて含まれています。

-----

## 2. サポートする量子化学計算手法

- **ハートリー・フォック法 (HF)**: RHF（閉殻系）、UHF（非制限開殻系）、ROHF（制限開殻系）。
- **密度汎関数理論 (DFT)**: B3LYP, PBE, PBE0, BLYP, BP86, CAM-B3LYP, $\omega\mathrm{B97X-D}$ などの各種交換相関汎関数。
- **ポスト・ハートリー・フォック電子相関手法**:
  - **MP2**: 2次メラー・プレセット摂動法
  - **CCSD**: 単励起・二重励起結合クラスター法
  - **CCSD(T)**: 摂動的3重励起補正を含む結合クラスター法
  - 参照波動関数として RHF / UHF / ROHF を選択可能
- **基底関数セット**: Pople 系（6-31G(d), 6-311G(d,p)）、Dunning 系相関一貫基底系（cc-pVDZ, cc-pVTZ, aug-cc-pVDZ）、Ahlrichs def2 系（def2-SVP, def2-TZVP）。

-----

## 3. 分子定義とオプション設定

- **電荷とスピン**: RDKit 分子から電荷とスピン多重度を自動判定。
- **溶媒効果モデル**: ddCOSMO 暗黙的溶媒モデルのコードをワンクリックで追加可能。
- **構造最適化ループ**: `geometric` や `pyberny` パッケージを用いた構造最適化スクリプトの出力にも対応。
- **リアルタイムプレビューとプリセット**: 生成される Python コードをリアルタイムに確認しながら編集・保存できます。ダイアログを開いたときにプリセットは適用されません。使うものを一覧から選びます（2026.12.24）。

-----

## 利用上の注意

HF/DFT の参照状態は RHF、UHF、ROHF、RKS、UKS、ROKS から選びます。メモリ、スレッド数、SCF サイクル、グリッドレベル、収束閾値を編集できます。生成スクリプトは電荷とスピンの整合性を確認します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。スクリプトを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: PySCF Calculator](./Plugin-PySCF-Calculator-JP) — MoleditPy 内で PySCF 計算を直接実行・可視化
- [プラグイン: Psi4 Input Generator](./Plugin-Psi4-Input-Generator-JP) — Psi4 入力生成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — 生成した PySCF スクリプトのクラスタ投入管理

-----

*このページは **PySCF Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
