# プラグイン: MOPAC Input Generator

**MOPAC Input Generator** は、MoleditPy の 3D 分子構造から [MOPAC](http://openmopac.net/) の半経験的分子軌道計算用入力ファイル（`.mop` / `.dat`）を作成するプラグインです。主要な計算タスクのテンプレート、キーワード管理、リアルタイムプレビューを提供します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Mopac_Input_Generator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ MOPAC Input Generator...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 計算手法とタスクテンプレート

- **半経験的手法（ハミルトニアン）**: PM7, PM6-D3H4, PM6, PM3, AM1, RM1, MNDO などの定番手法から選択可能。
- **タスクテンプレート**:
  - **一点エネルギー計算 (Single Point)**: `1SCF` キーワードによる電子状態計算。
  - **構造最適化 (Geometry Optimization)**: BFGS 法または固有値追跡（EF 法）による最安定構造探索。
  - **振動数解析 (Frequency Analysis)**: `FORCE` キーワードによる赤外（IR）スペクトルおよび熱力学的諸量の算出。
  - **遷移状態探索 (Transition State Search)**: `TS` キーワードによる鞍点構造の最適化。
  - **熱力学諸量 (Thermochemistry)**: ゼロ点振動エネルギー（ZPVE）、エンタルピー、ギブズ自由エネルギーの評価。
- **電荷とスピン多重度**: 現在の分子の形式電荷およびスピン多重度を RDKit から自動計算し、`CHARGE=n` や `SINGLET` / `DOUBLET` / `TRIPLET` / `MS=n` などのキーワードを自動生成します。

-----

## 2. キーワード管理とプリセット機能

- **カスタムキーワードの追加**: COSMO 溶媒モデル（例: `EPS=78.4`）や収束補助（`PULAY`, `GEO-OK`）など、任意の追加キーワードを自由に入力可能。
- **プリセット保存**: 計算手法、キーワード、タイトルの組み合わせを名前付きプリセットとして保存し、次回以降ワンクリックで呼び出し可能。ダイアログを開いたときにプリセットは適用されません。使うものを一覧から選びます（2026.12.24）。
- **リアルタイムプレビュー**: 3行ヘッダーおよび直交座標ブロックで構成される MOPAC 入力ファイルの完成形をダイアログ内で確認しながら編集できます。

-----

## 利用上の注意

熱化学テンプレートは、PM7 の最適化と、その構造での `PM7 PRECISE OLDGEO FORCE THERMO` の 2 つのジョブを書きます（2026.12.24。以前は、描いた構造のほとんどで MOPAC が止まっていました）。以前の `PM7 FORCE THERMO` を保存したプリセットは、そのままです。電荷とスピンは専用コントロールで指定します。UHF/RHF/C.I. キーワードは整合する必要があり、高スピン RHF には明示的な C.I.／開殻設定が必要です。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。入力ファイルを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [GAMESS Input Generator Pro](https://github.com/HiroYokoyama/moleditpy_gamess_input_generator_pro) — GAMESS 計算入力の作成
- [プラグイン: PySCF Input Generator](./Plugin-PySCF-Input-Generator-JP) — PySCF 実行スクリプトの作成
- [プラグイン: Job Manager](./Plugin-Job-Manager-JP) — MOPAC 計算のクラスタ・ローカルキュー投入管理

-----

*このページは **MOPAC Input Generator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
