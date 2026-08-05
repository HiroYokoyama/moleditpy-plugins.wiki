# 公式プラグイン

このページは、MoleditPy の公式プラグインコレクション — [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins)（`REGISTRY/plugins.json` が、ブラウザ版 [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/) と **Plugin Installer** プラグインの両方が参照する権威あるインデックスです）に含まれるすべてのプラグインをカタログ化したものです。インストール方法は [Using Plugins](./Using-Plugins-JP) を参照してください。

大型プラグインのうち6つには、それぞれ専用の解説ページがあり、以下のエントリからリンクされています。

- [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)
- [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)
- [PySCF Calculator](./Plugin-PySCF-Calculator-JP)
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP)
- [CIF Viewer](./Plugin-CIF-Viewer-JP)
- [PMEFF](./Plugin-PMEFF-JP)

特に断りのない限り、以下のすべてのプラグインは Windows、macOS、Linux、WSL および Python `>=3.9, <3.15` に対応しており、作者は HiroYokoyama です。

-----

## 一覧表

| プラグイン | カテゴリ | バージョン | メニューの場所 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| [Paste XYZ](#paste-xyz) | File | 2026.07.31 | `File ▸ Paste XYZ...` | |
| [Paste from ChemDraw](#paste-from-chemdraw) | File | 2026.07.31 | `Edit ▸ Paste from ChemDraw` | Ctrl+Shift+V |
| [OpenBabel Conversion Tool](#openbabel-conversion-tool) | File | 2026.07.31 | フォールバックのファイルインポーター + `Export ▸ Export via OpenBabel...` | |
| [Cube File Viewer](#cube-file-viewer) | File | 2026.07.31 | `.cube`/`.cub` ファイルオープナー | |
| [Cube File Viewer Advanced](#cube-file-viewer-advanced) | File | 2026.07.31 | `.cube`/`.cub` ファイルオープナー | PBR/SSAO レンダリング |
| [Mapped Cube Viewer](#mapped-cube-viewer) | File, Analysis | 2026.07.31 | Plugins メニュー（レガシー） | 1つの cube をもう1つの等値面にマッピング |
| [Orbital Comparator](#orbital-comparator) | Analysis, Visualization | 2026.07.31 | Plugins メニュー（レガシー） | cube を最大4つまで同時表示 |
| [Encrypted Project](#encrypted-project) | File | 2026.07.30 | `.pmeenc` オープナー + `Export ▸ Export Encrypted (.pmeenc)...` | AES-128 |
| [Gaussian FCHK Loader](#gaussian-fchk-loader) | File, DFT | 2026.06.26 | `.fchk`/`.fck`/`.fch` オープナー（ディスパッチャー） | メニュー項目なし |
| [Gaussian Freq Analyzer](#gaussian-freq-analyzer) | Analysis, DFT, File | 2026.07.31 | `.fchk` オープナー（FCHK Loader経由） | IR + 基準振動 |
| [Gaussian MO Analyzer](#gaussian-mo-analyzer) | Analysis, DFT, File, Visualization | 2026.08.01 | `.fchk` オープナー | zip パッケージとして配布 |
| [ORCA Freq Analyzer](#orca-freq-analyzer) | Analysis, DFT, File | 2026.08.01 | `.out`/`.log` オープナー | IR + 基準振動 |
| [Blender Export](#blender-export) | File, Visualization | 2026.07.31 | `Export ▸ Export to Blender Script...` | 素の bpy スクリプト |
| [POV-Ray Export](#pov-ray-export) | File, Visualization | 2026.07.31 | `Export ▸ Export to POV-Ray Scene...` | |
| [xTB Optimizer](#xtb-optimizer) | Optimization | 2026.07.31 | `3D Edit ▸ xTB Optimizer…` | tblite 経由の GFN2/GFN1-xTB |
| [All-Trans Optimizer](#all-trans-optimizer) | Optimization | 2026.07.30 | `3D Edit ▸ All-Trans Optimizer` | |
| [Complex Molecule Untangler](#complex-molecule-untangler) | Optimization | 2026.07.31 | Plugins メニュー（レガシー） | モンテカルロ法による立体障害解消 |
| [Conformational Search](#conformational-search) | Optimization | 2026.07.29 | `3D Edit ▸ Conformational Search...` | ETKDG サンプリング |
| [Step Optimizer](#step-optimizer) | Optimization | 2026.07.30 | `3D Edit ▸ Step Optimizer...` | 1ステップごとのライブアニメーション |
| [PMEFF](./Plugin-PMEFF-JP) | Optimization | 1.4.0 | Optimize 3D の選択可能な手法 + `Analysis`/`Settings`/`3D Edit` | 全周期表対応のフォースフィールド — **[詳細ページ](./Plugin-PMEFF-JP)** |
| [Symmetry Analyzer](#symmetry-analyzer) | Analysis | 2026.07.31 | `3D Edit ▸ Symmetrize...` | 点群 + 対称化 |
| [Compound Info Report](#compound-info-report) | Analysis | 2026.07.31 | `Analysis ▸ Compound Info Report...` | |
| [MS Spectrum Simulation Neo](#ms-spectrum-simulation-neo) | Analysis | 2026.07.31 | Analysis メニュー（`add_analysis_tool`） | |
| [Molecule Comparator](#molecule-comparator) | Analysis, Visualization | 2026.07.31 | Plugins メニュー（レガシー） | 複数分子の RMSD/アラインメント |
| [Atom Colorizer](#atom-colorizer) | Utility, Visualization | 2026.07.31 | Plugins メニュー（レガシー） | |
| [Bond Colorizer](#bond-colorizer) | Utility, Visualization | 2026.07.31 | Plugins メニュー（レガシー） | |
| [VDW Radii Overlay](#vdw-radii-overlay) | Visualization | 2026.07.31 | 3D スタイルセレクター | 結合された VDW サーフェス |
| [Vector Viewer](#vector-viewer) | Utility, Visualization | 2026.07.31 | Plugins メニュー（レガシー） | 例：双極子モーメント |
| [Advanced Rendering](#advanced-rendering) | Visualization | 2026.07.31 | `Settings ▸ Advanced Graphics Settings` + 3D スタイル | ライティング/SSAO/EDL/PBR |
| [High Resolution Imager](#high-resolution-imager) | Utility, Visualization | 2026.06.27 | `Export ▸ High Resolution Screenshot...` | |
| [Dark Mode Theme](#dark-mode-theme) | Visualization | 2026.06.26 | なし — 自動適用 | `autorun()` |
| [MOPAC Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins メニュー（レガシー） | |
| [GAMESS Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins メニュー（レガシー） | |
| [PySCF Input Generator](#quantum-chemistry-input-generators) | DFT, Generator, Utility | 2026.07.31 | Plugins メニュー（レガシー） | |
| [Psi4 Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins メニュー（レガシー） | |
| [NWChem Input Generator](#quantum-chemistry-input-generators) | DFT, Generator | 2026.07.31 | Plugins メニュー（レガシー） | |
| [ORCA xyz2inp GUI](#orca-xyz2inp-gui) | DFT, File, Generator | 2026.04.11 | Plugins メニュー（レガシー） | XYZ + テンプレート |
| [ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) | DFT, Generator | 3.4.4 | `Export ▸ ORCA Input...` | **[詳細ページ](./Plugin-ORCA-Input-Generator-Pro-JP)** |
| [ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) | Analysis, DFT, File | 3.13.3 | `.out` オープナー + `Extensions ▸ ORCA Result Analyzer` | **[詳細ページ](./Plugin-ORCA-Result-Analyzer-JP)** |
| [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) | File, Generator | 1.1.2 | `Export ▸ Gaussian Input...` | **[詳細ページ](./Plugin-Gaussian-Input-Generator-Pro-JP)** |
| [PySCF Calculator](./Plugin-PySCF-Calculator-JP) | DFT, Optimization, Visualization | 3.3.2 | `Extensions ▸ PySCF Calculator...` | macOS/Linux/WSL のみ — **[詳細ページ](./Plugin-PySCF-Calculator-JP)** |
| [CIF Viewer](./Plugin-CIF-Viewer-JP) | File | 1.3.0 | `View ▸ CIF Viewer Panel` + `.cif` オープナー | **[詳細ページ](./Plugin-CIF-Viewer-JP)** |
| [Metadata Saver](#metadata-saver) | Utility | 2026.07.31 | `Settings ▸ Metadata Saver...` | デバッグ/トレース用メタデータ |
| [Settings Saver](#settings-saver) | Utility | 2026.07.31 | `Settings ▸ Presets...` | |
| [Structural Updater](#structural-updater) | Utility | 2026.07.31 | `Settings ▸ Structural Updater...` | |
| [Dummy Atom Mode](#dummy-atom-mode) | Utility | 2026.07.30 | 2D エディタのツールバートグル | `*` プレースホルダー原子 |
| [Plugin Installer](#plugin-installer) | Utility | 2026.07.31 | `Plugin ▸ Plugin Installer...` | |
| [Python Console](#python-console) | Utility | 2026.06.27 | Plugins メニュー（レガシー） | `mw`/`mol` がバインド済み |
| [XYZ Editor](#xyz-editor) | Utility, Visualization | 2026.07.31 | `3D Edit ▸ XYZ Editor...` | |
| [Bond Editor](#bond-editor) | Utility | 2026.07.31 | `3D Edit ▸ Bond Editor...` | |
| [Charge Editor](#charge-editor) | Utility | 2026.07.31 | `3D Edit ▸ Charge Editor...` | |
| [PubChem Name Resolver](#pubchem-name-resolver) | Utility | 2026.07.11 | Plugins メニュー（レガシー） | |
| [PubChem Structure Identifier](#pubchem-structure-identifier) | Utility | 2026.07.31 | Plugins メニュー（レガシー） | |
| [Chat with Molecule Neo (Gemini)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins メニュー（レガシー） | |
| [Chat with Molecule Neo (ChatGPT)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins メニュー（レガシー） | |
| [Chat with Molecule Neo (Local)](#chat-with-molecule-neo-family) | AI | 2026.07.31 | Plugins メニュー（レガシー） | ローカルの OpenAI 互換サーバー |
| [MCP Server](#mcp-server) | AI | 1.5.2 | バックグラウンドサービス | Model Context Protocol |
| [NICS Placer](#nics-placer) | Analysis, DFT | 2.2.0 | `3D Edit ▸ NICS Placer...` / `NICS Grid (2D, 3D)...` | |
| [ORCA NICS Analyzer](#orca-nics-analyzer-hidden-entry) | Analysis, Visualization | 0.2.0 | `Analysis ▸ ORCA NICS Analyzer...` | 非表示のレジストリエントリ — 注記参照 |
| [Molibrary Browser](#molibrary-browser) | File | 1.1.0 | — | 社内ネットワーク化学データベースクライアント |
| [Rotation Giffer](#rotation-giffer) | File | 1.3.2 | `Export ▸ Generate Rotation GIF...` | |
| [Auto Rotator](#auto-rotator) | Visualization | 1.0.0 | `View ▸ Auto Rotator...` | カメラのライブ回転 |
| [3D Molecule on 2D](#3d-molecule-on-2d) | File, Visualization | 3.1.4 | `Settings ▸ 3D Molecule on 2D...` | 2D キャンバス上の奥行き表現 |
| [Reaction Sketcher](#reaction-sketcher) | File, Utility, Visualization | 3.3.8 | 2D キャンバスのツールバー | 反応式描画ツール |
| [DECIMER Image Importer](#decimer-image-importer) | File, Visualization | 1.0.1 | `File ▸ Import from Image (DECIMER)...` | |
| [Blender Export Pro](#blender-export-pro) | Visualization | 1.0.2 | `Extensions ▸ Blender Export Pro...` | 36種類のスタイライズプリセット |
| [NMR Predictor (nmrshiftdb2)](#nmr-predictor-nmrshiftdb2) | Analysis | 2.4.0 | `Analysis ▸ NMR Prediction (nmrshiftdb2)` | JRE が必要 |
| [Strain Homodesmotic Reaction Generator](#strain-homodesmotic-reaction-generator) | DFT | 0.7.0 | Analysis メニュー（`add_analysis_tool`） | |

-----

## File / インポート・エクスポート

### Paste XYZ

クリップボードの XYZ 形式座標を、そのまま新しい3D分子としてペーストします。依存関係なし。メニュー：`File ▸ Paste XYZ...`。

### Paste from ChemDraw

ChemDraw のクリップボードデータ形式（MDLCT/MDLSK）を解析し、ChemDraw からコピーした構造をそのまま MoleditPy にペーストできるようにします。ChemDraw 25.5 で開発・検証済み。依存関係：RDKit。メニュー：`Edit ▸ Paste from ChemDraw`（Ctrl+Shift+V）。

### OpenBabel Conversion Tool

Open Babel が理解できるあらゆる形式に対応する、優先度の低いフォールバックファイルインポーター（`register_file_opener(..., priority=-1)`）として登録され、複数分子のインポートにも対応します。加えて `Export ▸ Export via OpenBabel...` アクションも提供します。依存関係：`openbabel-wheel`。

### Cube File Viewer

Gaussian Cube ファイル（軌道、密度、その他の体積データ）を可視化します。`.cube`/`.cub` をファイルオープナーとして登録します — メニュー項目はなく、cube ファイルを開くかドラッグするだけです。依存関係：RDKit、PyVista、NumPy。

### Cube File Viewer Advanced

基本版の Cube Viewer と同じ cube 可視化の役割を持ちますが、Advanced Rendering と同じ PBR/SSAO その他のポストプロセッシングパイプラインで描画します。こちらも `.cube`/`.cub` ファイルオープナーです。依存関係：RDKit、PyVista、NumPy、PyQt6。

### Mapped Cube Viewer

あるスカラー特性（例：ESP）を、別の cube ファイル（例：電子密度）から生成した等値面上にマッピングします — いわゆる「ESP マッピング密度サーフェス」プロットの定番手法です。レガシーの `run(mw)` プラグインとして **Plugins** メニューに自動登録されます。依存関係：NumPy、PyVista、PyQt6、RDKit。

### Orbital Comparator

最大4つの `.cube` ファイルを並べて読み込み・比較します — それぞれに独自の色、等値、不透明度、レンダリングスタイルを設定可能です。レガシーの `run(mw)` プラグイン（Plugins メニュー）で、条件付きで cube ファイルオープナーも登録します。依存関係：PyQt6、NumPy、PyVista。

### Encrypted Project

分子/プロジェクトデータを AES-128 パスワード保護付きで `.pmeenc` ファイルに保存します — `.pmeenc` ファイルオープナーと `Export ▸ Export Encrypted (.pmeenc)...` アクションの両方を登録します。依存関係：`cryptography`。

### Gaussian FCHK Loader

ビューアそのものではなく、賢いディスパッチャーです。`.fchk`/`.fch`/`.fck` を高優先度（100）のファイルオープナーとして登録し、ファイルの内容に応じて Gaussian Freq Analyzer か Gaussian MO Analyzer のどちらかに処理を引き渡します。メニュー項目なし。依存関係：PyQt6。

### Gaussian Freq Analyzer

Gaussian FCHK ファイルの振動数を解析します：IR スペクトル表示、アニメーション付き基準振動、アニメーションの GIF エクスポート。上記の FCHK Loader を通じた `.fchk` 拡張子の関連付け、またはレガシーの Plugins メニューエントリから開きます。自身の直接的なメニューアクションは、そのディスパッチに一本化するため無効化されています。依存関係：RDKit、PyQt6、NumPy、Pillow。

### Gaussian MO Analyzer

Gaussian FCHK ファイルから分子軌道を可視化するために、その場で Cube ファイルを生成します。S、P、D、F、球面調和の G 殻に対応 — 特筆すべきは、正確にレンダリングできない基底関数を持つファイルは、誤った曲面を黙って表示するのではなく **拒否する** 点です。ほとんどの同梱プラグインが単一の `.py` ファイルであるのに対し、複数ファイルの zip パッケージ（`gaussian_fchk_mo_analyzer/`）として配布されます。`.fchk`/`.fch`/`.fck`（優先度10）とドラッグ&ドロップハンドラーを登録します。依存関係：RDKit、NumPy、PyVista、PyQt6。

### ORCA Freq Analyzer

Gaussian Freq Analyzer の ORCA 出力版です：ORCA の `.out`/`.log` ファイルから IR スペクトル、アニメーション付き基準振動、GIF エクスポートを提供します。依存関係：RDKit、PyQt6、NumPy、Pillow。

### Blender Export

現在の分子を、素の Blender Python（`bpy`）スクリプトとしてエクスポートします。Blender 内で実行すると3Dシーンを再現できます — MoleditPy 側のマシンに Blender をインストールする必要はありません。`Export ▸ Export to Blender Script...`。依存関係：RDKit、NumPy、PyQt6。（より高機能な別プラグイン **Blender Export Pro** とは別物です。下記「AI 関連のスタンドアロンプラグイン」の節を参照。）

### POV-Ray Export

現在のシーンを、MoleditPy 外部でのプロフェッショナルなレイトレーシングレンダリング用に POV-Ray シーンファイルとしてエクスポートします。`Export ▸ Export to POV-Ray Scene...`。依存関係：RDKit、NumPy、PyQt6。

-----

## Optimization

### xTB Optimizer

[tblite](https://github.com/tblite/tblite) パッケージ経由の半経験的 xTB 手法（GFN2-xTB、GFN1-xTB）による構造最適化を、バックグラウンドスレッドで実行します。`3D Edit ▸ xTB Optimizer…`。依存関係：`tblite`、`ase`。**Windows での注意：** tblite は conda-forge からインストールしてください（`mamba install -c conda-forge tblite-python ase`）— PyPI には Windows 用ホイールがありませんが conda-forge チャンネルにはあるため、レジストリ上ではこのプラグインは OS 制限なしとして扱われています。

### All-Trans Optimizer

フォースフィールドによる緩和を行わず、純粋に幾何学的にアルキル鎖をオールトランス配座に伸展させるツールです。`3D Edit ▸ All-Trans Optimizer`。依存関係：RDKit。

### Complex Molecule Untangler

複雑な、あるいはおおまかに描かれた分子の立体的な衝突を解消する、モンテカルロ法ベースのツールです — ペーストまたは生成された構造で原子が重なってしまっている場合に有用です。レガシーの `run(mw)`（Plugins メニュー）。依存関係：RDKit。

### Conformational Search

RDKit の ETKDG ベースのコンフォメーションサンプリングとエネルギー最小化を実行し、低エネルギーのコンフォマーを探索します。`3D Edit ▸ Conformational Search...`。依存関係：RDKit。

### Step Optimizer

各最小化ステップをライブ3Dアニメーションで表示する、インタラクティブなステップごとのフォースフィールド最適化ツールです。構造がリアルタイムで緩和していく様子を見ることができ（おかしいと思えば早期に停止できます）。`3D Edit ▸ Step Optimizer...`。依存関係：RDKit。

### PMEFF

全周期表（Z=1〜118）をカバーする、自己完結型の汎用フォースフィールドです — 全項目の詳細な内訳、Metal Geometry Override ツール、2つの Analysis メニュー診断機能については、専用の **[PMEFF プラグインページ](./Plugin-PMEFF-JP)** を参照してください。

-----

## Analysis

### Symmetry Analyzer

分子の点群対称性を解析し、構造を理想的なジオメトリに対称化できます。`3D Edit ▸ Symmetrize...`。依存関係：RDKit、PyQt6、pymatgen。

### Compound Info Report

化合物情報レポート（物性、アダクト、構造）を生成します — 合成した化合物を記録するのに便利です。`Analysis ▸ Compound Info Report...`。依存関係：RDKit、PyQt6。

### MS Spectrum Simulation Neo

RDKit の記述子を使って現在の分子のマススペクトルをシミュレートし、ガウス関数によるピークのブロードニングと、インタラクティブなズーム/パンに対応します。`add_analysis_tool` 経由で登録されるため、**Analysis** メニューに置かれます。依存関係：RDKit、NumPy、PyQt6。

### Molecule Comparator

複数の分子を3Dで比較し、RMSD を計算してアラインメントします — 右クリックの「Export Coordinates as MOL/XYZ」アクションも追加します。レガシーの `run(mw)`（Plugins メニュー）。依存関係：RDKit、PyQt6。

-----

## Visualization

### Atom Colorizer

3Dビューアで原子を選択し、色を適用します。設定はプロジェクトとともに保存されます。レガシーの `run(mw)`（Plugins メニュー）。依存関係：NumPy、PyVista、PyQt6。

### Bond Colorizer

Atom Colorizer の結合版です — 3Dビューアでインデックスや原子ペアによって結合を選択し、色付けします。レガシーの `run(mw)`（Plugins メニュー）。依存関係：NumPy、PyVista、PyQt6。

### VDW Radii Overlay

ファンデルワールス半径を、原子ごとの球ではなく PyVista を使って1つの結合されたサーフェスとして可視化します。選択可能な **3D レンダリングスタイル** として登録され、独自のメニュー項目はありません。依存関係：PyVista、NumPy、PyQt6。

### Vector Viewer

分子に付随するベクトル（例：双極子モーメント）を3Dで可視化し、その表示を PNG としてエクスポートできます。レガシーの `run(mw)`（Plugins メニュー）。依存関係：NumPy、PyQt6、PyVista。

### Advanced Rendering

シーンのライティング、影、ポストプロセッシングエフェクト（SSAO、Depth Peeling、EDL）、原子/結合のレンダリング（PBR、シルエット）をきめ細かく制御できます。選択可能な複数の3Dスタイルと `Settings ▸ Advanced Graphics Settings` を登録します。依存関係：PyVista、PyQt6、NumPy。

### High Resolution Imager

モニタのサイズに関係なく、任意の解像度で3Dビューの高解像度スクリーンショットを撮影します。`Export ▸ High Resolution Screenshot...`。依存関係：PyVista、PyQt6。

### Dark Mode Theme

読み込み時にアプリケーション全体にダークモードのスタイルシートを自動適用します — メニュー項目のない `autorun()` プラグインで、インストールして再起動するだけです。依存関係：PyQt6。

-----

## DFT / 入力ジェネレーター

### 量子化学入力ジェネレーター群

5つのプラグインが同じ設計を共有しています：レガシーの `run(mw)` ダイアログ（**Plugins** メニューに自動登録、`initialize()` なし）、「分子が読み込まれていません」という共通の警告ガード、そして特定の量子化学パッケージ向けのプレーンな入力テキスト作成に特化している点です。それぞれ依存関係は RDKit、PyQt6。

| プラグイン | 対象パッケージ |
| :--- | :--- |
| MOPAC Input Generator | [MOPAC](http://openmopac.net/) 半経験的計算 |
| GAMESS Input Generator | GAMESS (US) |
| PySCF Input Generator | 計算を直接実行するのではなく、スタンドアロンの PySCF Python スクリプトを生成します（実際に計算を実行したい場合は [PySCF Calculator](./Plugin-PySCF-Calculator-JP) 参照） |
| Psi4 Input Generator | Psi4 |
| NWChem Input Generator | NWChem |

### ORCA xyz2inp GUI

ORCA Input Generator Pro の、よりシンプルで古い兄弟分です：テンプレートを使って XYZ データから ORCA 入力ファイルを生成します。`moleditpy-plugins` 自体ではなく独自のリポジトリ（[`orca_xyz2inp`](https://github.com/HiroYokoyama/orca_xyz2inp)）から配布されていますが、そのダウンロードは同梱スタイルの単一 `.py` ファイルとしてレジストリに登録されています。レガシーの `run(mw)`（Plugins メニュー）。依存関係：RDKit、PyQt6。MoleditPy 3.0.0 まで互換性があります。

-----

## Utility

### Metadata Saver

デバッグ/トレース用のメタデータ（タイムスタンプ、ファイルパス、ユーザー名、OS 情報など）を `.pmeprj` プロジェクトファイルに保存し、デバッグやトレースに利用します。プラグイン自身の説明文でも警告されている通り、このデータを含むプロジェクトファイルを匿名のユーザーと共有しないでください。`Settings ▸ Metadata Saver...`。依存関係なし。

### Settings Saver

1つの統合ダイアログで設定プリセットの保存、読み込み、管理ができます。`Settings ▸ Presets...`。依存関係：PyQt6。

### Structural Updater

完全な再エンベッディングを行わずに、既存の3Dコンフォメーションに2D構造編集を反映させます — 置換基の追加など、最適化済みジオメトリの残りの部分を失いたくない小さな編集に便利です。`Settings ▸ Structural Updater...`。依存関係：RDKit、PyQt6。

### Dummy Atom Mode

メニューアクションではなくツールバートグルとして、2Dエディタにダミー原子（`*`）配置モードを追加します。依存関係：RDKit、PyQt6。

### Plugin Installer

公式レジストリに対する更新確認、新規プラグインのインストール、手動での再インストールを、すべて MoleditPy の中から行えます。`Plugin ▸ Plugin Installer...`。全体のインストールフローの中での位置づけは [Using Plugins §7](./Using-Plugins-JP#7-公式プラグインコレクション) を参照してください。依存関係：PyQt6。

### Python Console

アプリケーションに組み込まれたインタラクティブな Python インタープリタで、実行時のスクリプティング用に名前空間に `mw`（MainWindow）と `mol`（現在の分子）がバインドされています。レガシーの `run(mw)`（Plugins メニュー）。**サンドボックス化されていません** — 入力した任意のコードを実行できます。依存関係：RDKit、PyQt6。

### XYZ Editor

原子座標と元素記号のテーブルベースエディタで、ゴースト原子や、テーブル上での原子の直接的な追加/削除に対応しています。`3D Edit ▸ XYZ Editor...`。依存関係：RDKit、PyQt6。

### Bond Editor

テーブルベースの結合エディタです：結合の追加/削除、結合次数の変更、結合の片側をドラッグすることによる結合長の設定に加え、クリックで既存の結合を選択する、または2つの原子を順番にクリックして新しい結合を作成する3Dピックモードも備えています。`3D Edit ▸ Bond Editor...`。依存関係：RDKit、PyQt6、PyVista、NumPy。

### Charge Editor

原子ごとの形式電荷とラジカル電子数を編集できるテーブルベースエディタです。3Dビューで原子をクリックして選択し、結果としての全体の電荷とスピン多重度を確認できます — DFT の入力を正しく設定するのに便利です。`3D Edit ▸ Charge Editor...`。依存関係：RDKit、PyQt6、PyVista、NumPy。

### PubChem Name Resolver

PubChem PUG REST API 経由で、化学物質名や識別子を構造に解決します。レガシーの `run(mw)`（Plugins メニュー）。依存関係：`requests`、RDKit。

### PubChem Structure Identifier

化学物質名を解決し、PubChem から分子特性（名称、分子式、分子量）を取得します。レガシーの `run(mw)`（Plugins メニュー）。依存関係：RDKit、PyQt6。

-----

## AI

### Chat with Molecule Neo ファミリー

同一ツールの3つのバリエーションです — 現在読み込まれている分子について LLM とチャットでき、SMILES のコンテキストが会話に自動的に注入されます。3つとも独自のメニューアクションを持たないレガシーの `run(mw)` プラグイン（Plugins メニュー）で、依存関係として RDKit、PyQt6、`markdown`、`matplotlib` を共有しています。

| バリアント | バックエンド | 追加の依存関係 |
| :--- | :--- | :--- |
| Chat with Molecule Neo (Gemini) | Google Gemini | `google-genai` |
| Chat with Molecule Neo (ChatGPT) | OpenAI ChatGPT | `openai` |
| Chat with Molecule Neo (Local) | 任意のローカル OpenAI 互換サーバー | `openai`（クライアントライブラリのみ — OpenAI 自体へのクラウド呼び出しはありません。ただし PubChem 検索ステップで使う InChIKey は、ローカルモデルではなく PubChem へ送信される点に注意） |

### MCP Server

MoleditPy を [Model Context Protocol](https://modelcontextprotocol.io/) 経由で公開し、AI アシスタント（Claude Desktop など）がアプリケーションを直接操作できるようにします — ファイル/プラグインの検出、分子の検査、編集ツールなど。ダイアログベースのプラグインではなく、独自のリポジトリ（[`moleditpy-mcp_server`](https://github.com/HiroYokoyama/moleditpy-mcp_server)）から配布されるバックグラウンドサービスです。ホストアプリ自体を超える Python の依存関係はありません。

-----

## NICS / 芳香族性ツール

### NICS Placer

現在の3D構造中の環（芳香族・非芳香族の両方）を検出し、NICS(0)/NICS(1)± のプローブ位置に `Bq` ゴースト原子を配置します — NICS(1)± は SVD による最良適合環平面を使用し、NICS(0.5)/NICS(2) のようなバリアント用にプローブの高さを調整可能です。`custom_symbol` プロパティを通じて ORCA Input Generator Pro と互換性があり、プローブが生成される `.inp` にそのまま引き継がれます。付随する **Grid** モードでは、2D/3D スキャン用に矩形の平面/ボックス状のプローブを配置できます。`3D Edit ▸ NICS Placer...` と `3D Edit ▸ NICS Grid (2D, 3D)...`。依存関係：RDKit、PyQt6。

### ORCA NICS Analyzer（非表示エントリ）

NICS Placer のプローブから生成された ORCA の `.out` NMR 出力を読み込みます：プローブテーブル（NICS(0)/NICS(1)、NICS_zz、環平面からの距離、芳香族/反芳香族の分類）、1D 高さスキャン、2D 等高線マップ、3D ICSS 等値面表示に加え、CSV/PNG/PDF/SVG/Cube エクスポートに対応します。`Analysis ▸ ORCA NICS Analyzer...`。必須の依存関係：PyQt6、NumPy。matplotlib と PyVista はオプションです（対応するタブは、これらがなくても機能を落として動作します）。

> **注記：** このレジストリエントリは現在 `"visible": false` になっていますが、`plugins/_old/` にあるプラグイン群とは異なり、これは廃止されたプラグインでは **ありません**（その `downloadUrl` は現在も有効な GitHub リリースを指しており、リポジトリ自体は登録済みバージョンより実際には進んでいます）。単に、まだ Plugin Explorer/Installer に表示されていないだけです。`supported_os` と `supported_python_version` のレジストリフィールドも、汎用対応を意味するデフォルト値ではなく未設定（`null`）のままです — このエントリが公開されるまでは互換性は未確認として扱ってください。

-----

## その他のスタンドアロンプラグイン

### Molibrary Browser

MoleditPy をローカルの **Molibrary** サーバー — スタンドアロンの社内ネットワーク化学構造・プロトコルデータベース — に接続し、構造の検索とインポートを行います。`moleditpy_*` という名前のリポジトリではなく、[`chem_db_web`](https://github.com/HiroYokoyama/chem_db_web) リポジトリから配布されています。依存関係：RDKit、PyQt6。

### Rotation Giffer

グローバル軸（X/Y/Z）またはローカルなビュー軸（Roll/Pitch/Yaw）を中心にカメラを周回させて、回転する GIF をエクスポートします。逆回転トグル、設定可能な合計角度（10°〜3600°）、フレーム数、FPS、透過背景でのエクスポート、GIF のカラーバンディングを避けるための SSAA と適応的なカラー量子化に対応しています。`Export ▸ Generate Rotation GIF...`。依存関係：PyVista、PyQt6。Pillow はオプションですが強く推奨されます（透過エクスポートと量子化パイプラインに必要）。

### Auto Rotator

選択した軸 — グローバル X/Y/Z、またはビュー相対の Roll/Elevation/Azimuth — を中心にカメラを周回させ続けることで、3Dビューアを連続的に回転させます。調整可能で符号反転もできる °/s 単位の速度で、ライブプレゼンテーション向けです（Rotation Giffer の、記録を行わない対になるツールです）。`View ▸ Auto Rotator...`。依存関係：PyVista、PyQt6、NumPy。

### 3D Molecule on 2D

3Dの奥行き表現、回転、3D対応のエクスポートを2Dエディタに持ち込みます：距離に基づく2D原子/結合の奥行きフェード着色、2Dキャンバス上で原子や結合をドラッグして分子全体を重心周りに回転させる機能、「Clean Up 3D」スマート同期アクション（位置のみ変わっていれば高速な再アラインメント、トポロジーが変わっていれば完全な再エンベッディング）、そして実際の Z 座標を平坦化せずに保持する `.mol` エクスポーターです。`Settings ▸ 3D Molecule on 2D...`。依存関係：RDKit、PyQt6、NumPy。

### Reaction Sketcher

メインキャンバス上に、反応式描画専用の2Dツールセットを直接追加します：反応矢印（順方向、平衡、共鳴、逆合成、破線、反応なし）、単/二電子の巻き矢印、テキスト/プラス/マイナスの注釈、括弧（角括弧/丸括弧/波括弧）と円/楕円、グルーピング（Ctrl+G/Ctrl+U）と整列/分布ツール、化学記法の自動下付き文字対応の書体ツールバー（`H2O` と入力すると H₂O と表示される）、完全な Undo/Redo 統合、Shift+右クリックのコンテキストメニュー、15°角度スナップ（Alt 押下でバイパス可能）に対応しています。依存関係：RDKit、PyQt6。

### DECIMER Image Importer

化学構造の描画（PNG/JPG/JPEG）から、[DECIMER](https://github.com/Kohulan/DECIMER-Image_Transformer) ディープラーニングモデルを使って SMILES 構造を予測します。推論はバックグラウンドスレッドで実行され（通常10〜30秒）UI の応答性は保たれます。画像ファイルをメインウィンドウにドラッグ&ドロップしても予測がトリガーされます。`File ▸ Import from Image (DECIMER)...`。依存関係：`DECIMER`（TensorFlow を引き込みます）と Pillow — Windows では DECIMER より *先に* `tensorflow-cpu` をインストールしてください。また、このプラグインは PyQt6/PyVista との DLL 競合を避けるため、TensorFlow の推論を隔離されたサブプロセスで実行します。

### Blender Export Pro

ライブ3Dプレビュー付きの、スタイライズ/デフォルメされた Blender エクスポーターです：タブ形式のダイアログ（Presets、Atoms、Bonds、Deformation、Material、Scene、Export）、36種類の同梱プリセット（Classic Ball-and-Stick、CPK、Cute Cartoon、Glass Sculpture、Claymation、Neon Glow、Chrome Showroom など）、カスタム JSON プリセットの保存/読み込み、環パネル・環アウトラインのレンダリング（塗りつぶされた六角形プレート、または個別スタイル設定可能な外周チューブ）、そしてプレビューが生成されるスクリプトの結果をそのまま反映する、ワンクリックの `bpy` スクリプト生成に対応しています。`Extensions ▸ Blender Export Pro...` に加え、「Blender Export Pro (Preview)」という3Dスタイルも登録します。追加の Python 依存関係はなく、MoleditPy 側のマシンに Blender 自体は不要です。上記のよりシンプルな同梱プラグイン **Blender Export** とは別物です。

### NMR Predictor (nmrshiftdb2)

[nmrshiftdb2](https://nmrshiftdb.nmr.uni-koeln.de/) 予測エンジンを使って 1H と 13C の NMR シフトを予測し、インタラクティブなスティックスペクトルとして表示します。ピークやテーブル行にホバーすると、3Dビューの対応する原子がハイライトされます。`Analysis ▸ NMR Prediction (nmrshiftdb2)`。依存関係：RDKit、PyVista、NumPy、matplotlib、PyQt6 — **さらに `PATH` 上に Java 実行環境（JRE 8+）** が必要です。予測エンジン自体が Python パッケージではなく nmrshiftdb2 の Java ライブラリ（同梱の `.jar` ファイル）だからです。これは Python 以外のランタイム要件を持つ唯一の公式プラグインです。

### Strain Homodesmotic Reaction Generator

歪んだ、あるいは束縛された分子に典型的な結合環境（ケトン、アルデヒド、第一/第二/第三アミン、伸長したアルカン）を検出し、MILP ソルブによってホモデスモティック/等デスミック反応のバランスの草案を構築します（SciPy が利用できない場合は単純な元素バランスにフォールバック）。インタラクティブな色分けされた反応式表示、参照種を MoleditPy に直接読み込み直す機能、CSV/HTML/TXT エクスポートに対応しています。生のメニューパスではなく `add_analysis_tool` 経由で登録されるため、**Analysis** メニューに「Homodesmotic Reaction」として表示されます。依存関係：NumPy、SciPy。MoleditPy 3.0.0 まで互換性があります（他のほとんどのプラグインが要求する 4.0.0 より古いフロアです）。

-----

## 廃止されたプラグイン

以下のプラグインは `moleditpy-plugins/plugins/_old/` に凍結されており（レジストリエントリは `"visible": false` で、古いダウンロードリンクが壊れないようにするためだけに保持されています）、現行のカタログには含まれません：Animated XYZ Player、Chat with Molecule（Neo 以前）、Gaussian Input Generator、Gaussian Input Generator Neo、Hello World、Hello World Folder Plugin、MS Spectrum Simulation（Neo 以前）、ORCA Input Generator、ORCA Input Generator Neo、Version Checker。

-----

## 関連ページ

- [Using Plugins](./Using-Plugins-JP) — プラグインのインストール、管理、信頼性について
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP)
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)
- [Plugin: PySCF Calculator](./Plugin-PySCF-Calculator-JP)
- [Plugin: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP)
- [Plugin: CIF Viewer](./Plugin-CIF-Viewer-JP)
- [Plugin: PMEFF](./Plugin-PMEFF-JP)
