> **ナビゲーション**: [ホーム (Home)](./Home) | [公式プラグイン一覧](./Official-Plugins-JP) | [English (英語)](./What-You-Can-Do-with-Plugins) | [本体マニュアル: プラグインの使い方](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins-JP)

[互換性・ライセンス・セキュリティ](./Compatibility-and-Security-JP)

# プラグインでできること：代表的なユースケースとおすすめプラグイン

MoleditPy には、量子化学計算の入力作成、計算後解析、AI 分子アシスタント、周期的スラブモデリング、論文用レイトレーシング描画まで、**豊富な公式プラグイン**が揃っています。

本ガイドは次の2部構成です：
- **第1部：代表的なユースケースとおすすめワークフロー** — 目的ごとのプラグイン組み合わせ実践例
- **第2部：課題・解決策一覧表** — よくある目的と、それに使うプラグイン

すべてのプラグインは[公式プラグイン一覧](./Official-Plugins-JP)を参照してください。

---

## 第1部：代表的なユースケースとおすすめワークフロー

### ユースケース 1: DFT 計算の準備・実行・解析（ORCA / Gaussian / PySCF）
**シナリオ**: 目的の分子や錯体を 2D/3D で描き、構造最適化、電子スピン・電荷設定、入力ファイル生成、計算実行、そして電子状態や振動スペクトルの解析までを行いたい。

* **推奨ツールチェーン**:
  1. **構造最適化（DFT前の前処理）**:
     - **標準機能（推奨・全プラットフォーム対応）**: まずは MoleditPy 本体の **3D 最適化**（`Ctrl+L`、MMFF94s / MMFF94 / UFF）を実行するのが最も手軽かつ推奨されます。Windows, macOS, Linux すべての環境で追加パッケージなしで即座に動作します。
     - **独自ユニバーサル力場プラグイン**: 典型的な力場が対応していない金属錯体や重元素を含む場合は、外部バイナリ不要で全周期表（$Z=1..118$）をカバーし、項別エネルギー分解を備えた [**`pmeff_plugin`**](./Plugin-PMEFF-JP) が便利です。PMEFF は DFT 前の初期構造づくり向けの近似力場です。物理的な波数や正確な IR/Raman スペクトルには量子化学計算を使ってください。
     - **半経験的量子化学計算 (xTB)**: Linux や macOS（または Windows で conda-forge 利用時）であれば、[**`xtb_optimizer`**](./Plugin-xTB-Optimizer-JP)（tblite/ASE による GFN2-xTB / GFN1-xTB）を用いることで半経験的量子化学レベルの高精度な初期緩和が可能です。（※Windows では tblite の公式 PyPI ホイールが提供されていないため、conda-forge 経由での導入が必要となります）。
  2. **形式電荷とスピン多重度の設定**:
     - **本体 2D エディタ（標準）**: プラグインを使用しなくても、MoleditPy 本体の 2D キャンバス上でショートカットキー（`+` / `-` で形式電荷増減、`.` でラジカル切替）やクリック操作により各原子の電荷やラジカル状態を直接設定できます。
     - **任意のテーブル編集ツール**: 3D 上で直接作業しており、表計算形式での一覧編集や 3D ピック連動、全電荷とスピン多重度（$2S+1$）の自動合算表示を利用したい場合にのみ、オプションとして [**`charge_editor`**](./Plugin-Charge-Editor-JP) を補助的に使用できます。
  3. **芳香属性プローブの配置（任意）**:
     - NICS による芳香属性計算を行う場合は、事前に [**`nics_placer`**](./Plugin-NICS-Placer-JP) を起動して芳香環中心を自動検出し、NICS(0) 環重心および上下 1.0 Å の NICS(1) プローブ位置へ Bq または H: ゴースト原子を自動配置。
  4. **DFT 入力ファイルの生成**:
     - **ORCA**: [**`orca_input_generator_pro`**](./Plugin-ORCA-Input-Generator-Pro-JP)（キーワード構文検証、ブロックビルダー、CPCM/SMD 溶媒、Bq ゴースト原子記号に対応）。
     - **Gaussian**: [**`gaussian_input_generator_pro`**](./Plugin-Gaussian-Input-Generator-Pro-JP)（マルチステップ計算、ルートセクション構文チェック、Link0 コマンド、溶媒モデル設定）。
     - **PySCF**: [**`pyscf_input_generator`**](./Plugin-PySCF-Input-Generator-JP) で Python 実行スクリプトを出力、または [**`pyscf_calculator`**](./Plugin-PySCF-Calculator-JP) を使って MoleditPy 内で直接単一エネルギー・GeomeTRIC 最適化・振動解析を実行。
     - **その他の計算プログラム**: [**`mopac_input_generator`**](./Plugin-MOPAC-Input-Generator-JP)、[**`gamess_input_generator_pro`**](./Plugin-GAMESS-Input-Generator-Pro-JP)、[**`psi4_input_generator`**](./Plugin-Psi4-Input-Generator-JP)、[**`nwchem_input_generator`**](./Plugin-NWChem-Input-Generator-JP)。
  5. **スパコン投入とキュー管理**:
     - [**`job_manager`**](./Plugin-Job-Manager-JP) でリモート計算クラスタ（SLURM, PBS, SGE, LSF 等）へ SSH 経由でジョブ投入、依存関係チェイニング、キュー監視、結果ファイル回収。
  6. **計算結果・物性の解析**:
     - **ORCA 出力の総合解析（推奨）**: ORCA の `.out` ファイルを [**`orca_result_analyzer`**](./Plugin-ORCA-Result-Analyzer-JP) で読み込むことで、SCF エネルギー収束、分子軌道エネルギー準位図 (HOMO/LUMO)、赤外 (IR) 振動スペクトル、TD-DFT UV-Vis 吸収スペクトル、NMR 遮蔽テンソルを 1 つの統合ダッシュボードで一括解析できます。
     - **Gaussian 出力の総合解析**: Gaussian の `.log`/`.out` や `.fchk`/`.fch` を [**`gaussian_result_analyzer`**](./Plugin-Gaussian-Result-Analyzer-JP) で読み込むと、SCF の推移、分子軌道の 3D 表示、基準振動アニメーションと GIF 出力付きの IR スペクトル、熱化学、TD-DFT、NMR を解析できます。ORCA の基準振動と IR スペクトルは上記の `orca_result_analyzer` で扱えます。
     - **NICS 芳香属性マップ**: [**`orca_nics_analyzer`**](./Plugin-ORCA-NICS-Analyzer-JP) で 2D 遮蔽等高線マップおよび 3D ICSS 等値面を表示。
     - **その他の出力**: [**`gamess_result_analyzer`**](./Plugin-GAMESS-Result-Analyzer-JP)、[**`vasp_result_analyzer`**](./Plugin-VASP-Result-Analyzer-JP)、[**`quantum_espresso_result_analyzer`**](./Plugin-Quantum-ESPRESSO-Result-Analyzer-JP)、[**`molden_analyzer`**](./Plugin-Molden-Analyzer-JP)。

---

### ユースケース 2: 表面科学・結晶スラブモデル・周期的 DFT（VASP / Quantum ESPRESSO / CP2K）
**シナリオ**: 触媒や材料の CIF ファイルから特定の結晶面を切り出し、真空層を付加してスラブモデルを作成し、周期的平面波 DFT 入力を生成したい。

* **推奨ツールチェーン**:
  1. **結晶構造・単位格子の確認**: [**`cif_viewer`**](./Plugin-CIF-Viewer-JP) で `.cif` ファイルを読み込み、単位格子、スーパーセル ($2\times2\times2$ 等)、分数座標テーブルを表示。
  2. **スラブの切り出し**: [**`slab_builder`**](./Plugin-Slab-Builder-JP) を開き、ミラー指数 $(hkl)$、層数、真空層の厚み（$\text{\AA}$）、終端原子を指定してスラブモデルを生成・CIF 出力。
  3. **周期的 DFT 入力生成**:
     - **VASP**: [**`vasp_input_generator`**](./Plugin-VASP-Input-Generator-JP)（`POSCAR`, `INCAR`, `KPOINTS` および推奨 PAW POTCAR 設定）。
     - **Quantum ESPRESSO**: [**`qe_input_generator`**](./Plugin-Quantum-ESPRESSO-Input-Generator-JP)（真空ボックス付与、k点メッシュ、擬ポテンシャル定義を含む `pw.x` 入力）。
     - **CP2K**: [**`cp2k_input_generator`**](./Plugin-CP2K-Input-Generator-JP)（Quickstep 入力、GTH/MOLOPT 擬ポテンシャル、OT 解法設定）。
  4. **クラスタへの投入**: [**`job_manager`**](./Plugin-Job-Manager-JP) を通じて計算サーバーのジョブキューへ投入。

---

### ユースケース 3: 配座探索・絡まった柔軟鎖やアルキル鎖の整形
**シナリオ**: 長いアルキル鎖や柔軟な環構造が立体障害を起こして絡まり、不自然な配座になっている。

* **推奨ツールチェーン**:
  1. **立体衝突の解消**: [**`complex_molecule_untangler`**](./Plugin-Complex-Molecule-Untangler-JP)（モンテカルロ衝突解消）を実行し、重なり合った環や側鎖を自動でほどく。
  2. **アルキル鎖の直線化**: [**`all-trans_optimizer`**](./Plugin-All-Trans-Optimizer-JP) を適用し、折れ曲がった脂肪族鎖（C, N, O, P, S, Si 等のヘテロ原子鎖を含む）を一発で理想的な all-trans（アンチペリプラナー, $180^\circ$）ジグザグ配座に整形。
  3. **配座探索**: [**`conformational_search`**](./Plugin-Conformational-Search-JP) で低エネルギー配座群を自動サンプリングし、エネルギー順に並べます。

---

### ユースケース 4: 論文用高解像度図・表紙アート・3D アニメーション作成
**シナリオ**: 論文、スライド、TOC グラフィック用に、高品質なレイトレーシング図やスタイル加工された 3D 図、分子回転 GIF を作成したい。

* **推奨ツールチェーン**:
  1. **アプリ内高解像度キャプチャ**: [**`advanced_rendering`**](./Plugin-Advanced-Rendering-JP)（SSAO、PBR マテリアル、輪郭線、半透明デプスピーリング）を有効化し、[**`high_res_imager`**](./Plugin-High-Resolution-Imager-JP) で背景透過の 4K/8K 画像を出力。
  2. **視点の精密固定**: [**`camera_position_setter`**](./Plugin-Camera-Position-Setter-JP) で主要座標軸（$+X, -X, +Z$ 等）に揃えるか、視点をブックマーク保存して分子間で同一アングルを維持。
  3. **Blender / POV-Ray 連携**:
     - 標準レンダリング: [**`blender_export`**](./Plugin-Blender-Export-JP) で Blender 用 Python スクリプト (`bpy`) を生成。
     - 表紙・アート風レンダリング: [**`blender_export_pro`**](./Plugin-Blender-Export-Pro-JP) でカートゥーン、ガラス、クレイ、ローポリなどのスタイルを選択し、3D プレビューを見ながら出力。
     - POV-Ray: [**`povray_export`**](./Plugin-POV-Ray-Export-JP) で `.pov` シーンファイルを出力。
  4. **アニメーション・GIF**:
     - 分子の回転展示: [**`rotation_giffer`**](./Plugin-Rotation-Giffer-JP)（シームレスなループ GIF）または [**`auto_rotator`**](./Plugin-Auto-Rotator-JP)（ビューポート内連続ターンテーブル回転）。
     - 分子動力学 (MD) トラジェクトリ再生: [**`animated_xyz_giffer`**](./Plugin-Animated-XYZ-Giffer-JP)。

---

### ユースケース 5: AI 分子アシスタント・自動化
**シナリオ**: 分子の性質や合成経路について LLM に相談したい、あるいは外部のデスクトップ AI アシスタントから MoleditPy を操作したい。

* **推奨ツールチェーン**:
  1. **対話型 AI チャット**:
     - Google Gemini: [**`chat_with_molecule_neo`**](./Plugin-Chat-with-Molecule-Neo-Gemini-JP)（描画中分子の SMILES・物性を自動注入）。
     - OpenAI ChatGPT: [**`chat_with_molecule_neo_chatgpt`**](./Plugin-Chat-with-Molecule-Neo-ChatGPT-JP)。
     - 完全ローカル・オフライン LLM (Ollama, LM Studio 等): [**`chat_with_molecule_neo_local`**](./Plugin-Chat-with-Molecule-Neo-Local-JP)。
  2. **デスクトップ AI 連携**: [**`mcp_server`**](./Plugin-MCP-Server-JP) を起動し、Claude Desktop などのエージェントツールから Model Context Protocol 経由で MoleditPy の構造を読み書き。MCP クライアントには **Status & Settings** で作る Bearer トークンの設定を使います。

---

### ユースケース 6: 有機合成ルート検討・保護基導入・スペクトル予測
**シナリオ**: 試薬名から構造を呼び出し、保護基を一発で付け替え、反応式をまとめ、マススペクトルや NMR を予測したい。

* **推奨ツールチェーン**:
  1. **構造の呼び出し**:
     - 慣用名/CAS番号から: [**`pubchem_name_ressolver`**](./Plugin-PubChem-Name-Resolver-JP)、またはオフライン IUPAC 変換の [**`opsin_name_to_structure`**](./Plugin-OPSIN-Name-to-Structure-JP)。
     - 文献の画像から: [**`decimer_plugin`**](./Plugin-DECIMER-Image-Importer-JP)（AI 画像構造認識）。
     - ChemDraw から: [**`paste_from_chemdraw`**](./Plugin-Paste-from-ChemDraw-JP) でクリップボードから直接貼り付け。
  2. **置換基・官能基の導入**:
     - 2D: [**`group_template`**](./Plugin-Group-Template-JP) パレットから Boc, Ts, TBS, Fmoc など 310 種以上の略号をワンクリック配置。
     - 3D: [**`functional_group_replacer_3d`**](./Plugin-3D-Functional-Group-Replacer-JP) で 3D ビュー内の原子をクリックし、アルキル、アリール、ヘテロ環などの官能基へ置換（周囲の座標は維持）。
  3. **反応式の描画**: [**`reaction_sketcher`**](./Plugin-Reaction-Sketcher-JP) で矢印・条件テキストを配置して反応スキームを作成。
  4. **歪みエネルギーとホモデスモティック反応**: [**`strain_homodesmotic_reaction_generator`**](./Plugin-Strain-Homodesmotic-Reaction-Generator-JP) で原子の結合環境を分類し、環歪みエネルギー評価用の量論バランス反応式を自動構築。
  5. **物性・スペクトル予測**:
     - NMR シフト予測: [**`nmr_predictor_nmrshiftdb2`**](./Plugin-NMR-Predictor-nmrshiftdb2-JP) ($^1\text{H}$ / $^{13}\text{C}$)。
     - 2D NMR の相関ピーク予測: [**`nmr_2d_predictor_nmrshiftdb2`**](./Plugin-NMR-2D-Predictor-nmrshiftdb2-JP)（HSQC・HMBC・COSY・NOESY）。
      - マススペクトル予測: [**`ms_spectrum_simulation_neo`**](./Plugin-MS-Spectrum-Simulation-Neo-JP)（分子イオン同位体パターンシミュレーション）および [**`compound_info_report`**](./Plugin-Compound-Info-Report-JP)（付加イオン $[M+H]^+$, $[M+Na]^+$ 等の精密質量レポート）。

---

### ユースケース 7: 分子動力学（MD）計算の準備と解析（GROMACS / LAMMPS / OpenMM）
**シナリオ**: 溶液中の小分子、液体の混合物、水の箱に入れたタンパク質を MD で計算したい。周期系を組み立て、力場を割り当て、MD エンジン用の入力をそのまま実行できる形で書き出し、計算後の軌跡も確認したい。すべて MoleditPy の中で行いたい。

* **推奨ツールチェーン**:
  1. **系の構築**: [**`md_system_builder`**](./Plugin-MD-System-Builder-JP)（`MD ▸ MD System Builder...`）を開きます。タンパク質なら PDB ファイルを開いて **Prepare Protein**（水素、ヒスチジンの状態、ジスルフィド、末端）を押し、それ以外はセルを設定して分子を充填し、水とイオンで溶媒和します。
  2. **力場の割り当て**: [**`force_field_builder`**](./Plugin-Force-Field-Builder-JP) で系をパラメータ化します。小分子には同梱の OpenFF Sage 2.3.0、タンパク質には同梱の Amber ff14SB を使い、追加のインストールは要りません。GAFF/GAFF2 や GFN2-xTB 電荷は、対応するツールを入れれば使えます。結果を `moleditpy-mdff` ファイルに保存します。
  3. **エンジン用の入力**: 同じ `moleditpy-mdff` ファイルから各エンジンのファイルを書き出します。
     - **GROMACS**: [**`gromacs_input_generator`**](./Plugin-GROMACS-Input-Generator-JP) が `.gro`、`.top`、エネルギー最小化・平衡化・本計算用の `.mdp`、インデックスファイル、実行スクリプトを書き出します。
     - **LAMMPS**: [**`lammps_input_generator`**](./Plugin-LAMMPS-Input-Generator-JP) がデータファイルと対応する `in.*` スクリプトを書き出します。
     - **OpenMM**: [**`openmm_script_generator`**](./Plugin-OpenMM-Script-Generator-JP) が単独で動く Python の実行スクリプト、PDB、ForceField XML を書き出します。
  4. **計算機での実行**: [**`job_manager`**](./Plugin-Job-Manager-JP) でリモートの計算機に投入します。
  5. **表示と解析**: [**`large_system_viewer`**](./Plugin-Large-System-Viewer-JP) で軌跡を開き（リボン表示、数十万原子、再生。XTC、TRR、DCD は [**`md_trajectory_viewer`**](./Plugin-MD-Trajectory-Viewer-JP) で）、[**`trajectory_analysis`**](./Plugin-Trajectory-Analysis-JP) で RDF、MSD と拡散係数、RMSD/RMSF、回転半径、密度プロファイルを求めます。

---

## 第2部：課題・解決策一覧表

### 1. インポート・ファイル形式変換
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 多様な化学ファイル (PDB, InChI, CML 等) をインポートしたい | [**OpenBabel Conversion Tool**](./Plugin-OpenBabel-Conversion-Tool-JP) | `openbabel_conversion_tool` | OpenBabel を用いた複数分子ファイル対応の変換・読み込みダイアログ。 | `openbabel>=3.2.1,<3.3` |
| クリップボードの XYZ 座標テキストをファイル保存なしで即貼り付けたい | [**Paste XYZ**](./Plugin-Paste-XYZ-JP) | `paste_xyz` | クリップボードの XYZ 形式テキストを解析し、3D ビューへ直接読み込むダイアログ。 | 標準機能 |
| ChemDraw で描いた構造をクリップボードから直接貼り付けたい | [**Paste from ChemDraw**](./Plugin-Paste-from-ChemDraw-JP) | `paste_from_chemdraw` | ChemDraw のクリップボードデータを直接デコードして MoleditPy 分子として読み込み。 | ChemDraw 25.5 検証済 |
| 文献やスライドの画像・スクリーンショットから構造を復元したい | [**DECIMER Image Importer**](./Plugin-DECIMER-Image-Importer-JP) | `decimer_plugin` | ディープラーニング OCSR により画像 (PNG/JPG) から SMILES を自動予測して読み込み。 | `DECIMER`, `Pillow` |
| CIF ファイルから結晶構造や単位格子を可視化したい | [**CIF Viewer**](./Plugin-CIF-Viewer-JP) | `cif_viewer` | 単位格子、スーパーセル展開、分数座標、粉末X線回折パターンのプレビュー。 | `pymatgen` |
| 組織内・イントラネットの化学構造データベースと連携したい | [**Molibrary Browser**](./Official-Plugins-JP#molibrary-browser) | `molibrary` | ローカル Molibrary サーバーに接続し、構造検索や実験プロトコルのインポート・登録。 | Molibrary サーバー |
| 機密分子プロジェクトをパスワード付きで安全に保存したい | [**Encrypted Project**](./Plugin-Encrypted-Project-JP) | `encrypted_project` | AES-128 暗号化とパスワード保護による `.pmeenc` ファイルの保存・読み込み。 | `cryptography` |
| Gaussian の `.cube` ファイル（電子密度・分子軌道）を可視化したい | [**Cube File Viewer**](./Plugin-Cube-File-Viewer-JP) | `cube_file_viewer` | 等値面、正負の色分け、ワイヤーフレーム表示を備えた 3D 等値面ビューア。 | `pyvista`, `numpy` |
| Cube ファイルを PBR マテリアルやアンビエントオクルージョンで美麗に表示したい | [**Cube File Viewer Advanced**](./Plugin-Cube-File-Viewer-Advanced-JP) | `cube_file_viewer_advanced` | PBR 質感、SSAO、陰影効果を備えた高度なボリュームレンダリングビューア。 | `pyvista`, `numpy` |

---

### 2. 化合物名・同定・データベース
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 慣用名（カフェインなど）や CAS 番号から構造を検索・呼び出したい | [**PubChem Name Resolver**](./Plugin-PubChem-Name-Resolver-JP) | `pubchem_name_ressolver` | PubChem PUG REST API を検索し、2D/3D 構造をエディタへロード。 | インターネット接続 |
| 描いた分子の化学式・分子量・IUPAC 名を PubChem で調べたい | [**PubChem Structure Identifier**](./Plugin-PubChem-Structure-Identifier-JP) | `pubchem_structure_identifier` | PubChem を照会し、化学式・分子量・IUPAC 名を取得。 | インターネット接続 |
| 完全オフライン環境で系統的 IUPAC 名から構造へ変換したい | [**OPSIN Name to Structure**](./Plugin-OPSIN-Name-to-Structure-JP) | `opsin_name_to_structure` | OPSIN を用いた完全オフラインの IUPAC 名構造変換。 | Java JRE, `py2opsin` |
| 精密質量・付加イオン種 ($[M+H]^+$, $[M+Na]^+$ 等) の合成レポートを作りたい | [**Compound Info Report**](./Plugin-Compound-Info-Report-JP) | `compound_info_report` | 分子式、正確な質量、各種 MS 付加イオンの計算と印刷・PDF 出力。 | 標準機能 |

---

### 3. 2D 描画・置換基・反応式
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| よく使う保護基や置換基（Boc, Ts, TBS, Ph 等）を一発配置したい | [**Group Template**](./Plugin-Group-Template-JP) | `group_template` | 310種以上の保護基・置換基略号を一覧から選択してクリック配置するパレット。 | 標準機能 |
| 矢印や試薬条件の注釈を含む 2D 化学反応スキームを描きたい | [**Reaction Sketcher**](./Plugin-Reaction-Sketcher-JP) | `reaction_sketcher` | 反応矢印、プラス記号、テキスト注釈、PNG/SVG 出力を備えた反応式描画ツールバー。 | 標準機能 |
| R基や配位結合位置の目印としてダミー原子 (`*`) を配置したい | [**Dummy Atom Mode**](./Plugin-Dummy-Atom-Mode-JP) | `dummy_atom_mode` | ツールバーのトグルでダミー原子 (`*`) 配置モードを追加。 | 標準機能 |
| 3D 座標を壊さずに 2D 上での一部構造変更だけを反映させたい | [**Structural Updater**](./Plugin-Structural-Updater-JP) | `structural_updater` | 既存の 3D コンホメーションを維持したまま 2D の結合・原子変更を部分反映。 | 標準機能 |
| 2D スケッチ上に立体的な奥行き感を表示したい | [**3D Molecule on 2D**](./Plugin-3D-Molecule-on-2D-JP) | `3d_molecule_on_2d` | 奥行きに応じた色の濃淡、2D 上のドラッグによる回転、3D 座標を保った `.mol` 出力。 | 標準機能 |

---

### 4. 3D 配座・立体構造最適化
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 高精度な半経験的量子化学計算法 (GFN2-xTB) で高速最適化したい | [**xTB Optimizer**](./Plugin-xTB-Optimizer-JP) | `xtb_optimizer` | tblite/ASE による GFN2-xTB / GFN1-xTB バックグラウンド最適化（エネルギー遷移ログ付）。 | `tblite`, `ase` |
| 全周期表 ($Z=1..118$) に対応するユニバーサル力場で最適化したい | [**PMEFF Plugin**](./Plugin-PMEFF-JP) | `pmeff_plugin` | 外部プログラム不要の独自力場。項別エネルギー分解、振動極小判定を搭載。 | 標準機能 |
| GFN-xTB の一点計算・構造最適化・振動数・分子軌道の表示をアプリ内で行いたい | [**Tblite Calculator**](./Plugin-Tblite-Calculator-JP) | `tblite_calculator` | GFN2/GFN1/IPEA1-xTB のエネルギー、電荷、結合次数、垂直 IP/EA、ALPB/GBSA 溶媒和、構造最適化と IR 振動数、分子軌道の 3D 等値面表示と cube 保存。 | `tblite`（構造最適化と振動数には `ase`） |
| 非経験的 Hartree-Fock や DFT でアプリ内直接構造最適化を行いたい | [**PySCF Calculator**](./Plugin-PySCF-Calculator-JP) | `pyscf_calculator` | アプリ内 QM 計算（単一エネルギー、GeomeTRIC 構造最適化、振動解析、軌道可視化）。 | `pyscf`, `geometric` |
| 複雑に重なり合ったり絡まった立体構造の立体衝突を解消したい | [**Complex Molecule Untangler**](./Plugin-Complex-Molecule-Untangler-JP) | `complex_molecule_untangler` | モンテカルロ衝突解消法により、重なり合った環や側鎖を自動で引き離す。 | 標準機能 |
| 柔軟な分子の低エネルギー配座群を自動探索したい | [**Conformational Search**](./Plugin-Conformational-Search-JP) | `conformational_search` | RDKit による配座生成、エネルギー最小化を行い、エネルギー順に並べます。 | 標準機能 |
| 折れ曲がったアルキル鎖を一発で真っ直ぐなジグザグ配座に揃えたい | [**All-Trans Optimizer**](./Plugin-All-Trans-Optimizer-JP) | `all-trans_optimizer` | 非環式鎖の二面角（ヘテロ原子含む）を自動検出し、すべて $180^\circ$ に一括整形。 | 標準機能 |
| 力場による構造緩和アニメーションをリアルタイムに段階確認したい | [**Step Optimizer**](./Plugin-Step-Optimizer-JP) | `step_optimizer` | 力場最適化の過程を 3D アニメーションでステップごとに視覚的に追跡。 | 標準機能 |

---

### 5. 3D 座標編集・ゴースト原子
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 原子座標 $(x, y, z)$ や元素記号を表計算形式で直接編集したい | [**XYZ Editor**](./Plugin-XYZ-Editor-JP) | `xyz_editor` | テーブル形式の座標編集、ゴースト原子追加、3D ピック連動、水素付加調整。 | 標準機能 |
| 3D 上で結合長をミリ単位で指定したり、クリックで結合を作成/切断したい | [**Bond Editor**](./Plugin-Bond-Editor-JP) | `bond_editor` | 結合長・次数の直接変更、Kekulize、3D ビュー内クリックによる対話的結合編集。 | 標準機能 |
| 各原子の形式電荷とラジカル電子数を設定し、全電荷・多重度を確認したい | [**Charge Editor**](./Plugin-Charge-Editor-JP) | `charge_editor` | 原子ごとの形式電荷 ($-4..+4$) とラジカル数 ($0..4$) を編集、全電荷とスピン多重度 ($2S+1$) を自動集計。 | 標準機能 |
| 3D 空間で特定の原子を選択した官能基へ置換したい（周囲の座標は維持） | [**3D Functional Group Replacer**](./Plugin-3D-Functional-Group-Replacer-JP) | `functional_group_replacer_3d` | 3D ビュー内の原子をクリックして置換基を選択し、周囲の配座を維持したまま置換。 | 標準機能 |
| 芳香環中心を自動検出し、NICS(0)/NICS(1) のゴーストプローブを打ちたい | [**NICS Placer**](./Plugin-NICS-Placer-JP) | `nics_placer` | 環中心と上下 $1.0\,\text{\AA}$ の位置を自動検出し、Bq ゴースト原子を自動配置。 | 標準機能 |
| 環の結合長から、環ごとの芳香族性の指標 HOMA を求めたい | [**HOMA Analyzer**](./Plugin-HOMA-Analyzer-JP) | `homa_analyzer` | 環ごとの HOMA と EN/GEO。3D の環中心にラベルと、グラデーションの球・凡例を表示。環の一覧と結合長を CSV に。力場の構造には警告。 | `pyvista` |
| 結晶面を指定してスラブモデルを切り出し、真空層を設けたい | [**Slab Builder**](./Plugin-Slab-Builder-JP) | `slab_builder` | CIF からミラー指数 $(hkl)$ でスラブを切り出し、層数や真空厚みを指定して作成。 | `numpy`, `rdkit` |

---

### 6. DFT・量子化学計算 入力ファイル作成
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| ORCA の高機能な入力ファイルをキーワード検証付きで作成したい | [**ORCA Input Generator Pro**](./Plugin-ORCA-Input-Generator-Pro-JP) | `orca_input_generator_pro` | ORCA キーワードビルダー、ブロックエディタ、CPCM/SMD 溶媒、Bq 原子対応。 | 標準機能 |
| Gaussian 用入力 (`.gjf` / `.com`) を各種プリセットから作成したい | [**Gaussian Input Generator Pro**](./Plugin-Gaussian-Input-Generator-Pro-JP) | `gaussian_input_generator_pro` | ルートセクション構文チェック、メモリ・プロセッサ指定、マルチステップ計算対応。 | 標準機能 |
| PySCF 実行用 Python スクリプトを生成したい | [**PySCF Input Generator**](./Plugin-PySCF-Input-Generator-JP) | `pyscf_input_generator` | 計算条件や基底関数を設定した実行可能な PySCF Python スクリプトを生成。 | 標準機能 |
| GAMESS (US) 用の入力デッキを作成したい | [**GAMESS Input Generator Pro**](./Plugin-GAMESS-Input-Generator-Pro-JP) | `gamess_input_generator_pro` | メソッド、基底、ジョブ、物性のグループビルダー、ライブプレビュー、プリセット、入力の読み込み。 | 標準機能 |
| MOPAC 半経験的計算用入力を作成したい | [**MOPAC Input Generator**](./Plugin-MOPAC-Input-Generator-JP) | `mopac_input_generator` | PM7、PM6、AM1 などのキーワードと座標・電荷指定を含む入力を生成。 | 標準機能 |
| Psi4 用の入力スクリプトを作成したい | [**Psi4 Input Generator**](./Plugin-Psi4-Input-Generator-JP) | `psi4_input_generator` | メモリ、スレッド数、分子、基底関数、タスクを含む Psi4 入力ファイルを生成。 | 標準機能 |
| NWChem 用の入力ファイルを作成したい | [**NWChem Input Generator**](./Plugin-NWChem-Input-Generator-JP) | `nwchem_input_generator` | 理論と基底関数の指定を含む NWChem 入力ファイルを生成。 | 標準機能 |
| VASP 入力一式 (POSCAR, INCAR, KPOINTS) を作成したい | [**VASP Input Generator**](./Plugin-VASP-Input-Generator-JP) | `vasp_input_generator` | 真空セル中の分子または CIF 結晶から VASP 入力一式を生成（PAW POTCAR ガイド付）。 | `numpy`, `rdkit` |
| Quantum ESPRESSO pw.x 用入力ファイルを作成したい | [**Quantum ESPRESSO Input Generator**](./Plugin-Quantum-ESPRESSO-Input-Generator-JP) | `qe_input_generator` | 自動真空ボックス、k点メッシュ、擬ポテンシャル定義を含む `pw.x` 入力を生成。 | `numpy`, `rdkit` |
| CP2K Quickstep 用入力ファイルを作成したい | [**CP2K Input Generator**](./Plugin-CP2K-Input-Generator-JP) | `cp2k_input_generator` | セルパラメータ、GTH/MOLOPT 擬ポテンシャル、OT 解法を含む CP2K 入力を生成。 | `numpy`, `rdkit` |
| 結合環境を判別して環歪みエネルギー算出用のホモデスモティック反応式を作りたい | [**Strain Homodesmotic Reaction Generator**](./Plugin-Strain-Homodesmotic-Reaction-Generator-JP) | `strain_homodesmotic_reaction_generator` | 原子の結合環境を自動分類し、環歪みエネルギー算出用の量論バランス反応式を構築。 | `scipy`, `numpy` |

---

### 7. 計算結果解析・可視化
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| Gaussian の出力や FCHK を解析したい（振動数、分子軌道、TD-DFT、NMR） | [**Gaussian Result Analyzer**](./Plugin-Gaussian-Result-Analyzer-JP) | `gaussian_result_analyzer` | `.log`/`.out`/`.fchk`/`.fch` を読み込み、SCF の推移、分子軌道の 3D 表示、基準振動アニメーションと GIF 出力付きの IR スペクトル、熱化学、TD-DFT、NMR を表示。 | `matplotlib`, `Pillow` |
| ORCA 出力からエネルギー収束、軌道順位、TD-DFT 吸収スペクトルを総合解析したい | [**ORCA Result Analyzer**](./Plugin-ORCA-Result-Analyzer-JP) | `orca_result_analyzer` | ORCA 出力総合ポストプロセッサ（SCF 収束履歴、軌道準位図、TD-DFT UV-Vis、NMR 遮蔽）。 | `matplotlib` |
| ORCA 出力から 2D NICS 遮蔽等高線マップや 3D ICSS 等値面を描きたい | [**ORCA NICS Analyzer**](./Plugin-ORCA-NICS-Analyzer-JP) | `orca_nics_analyzer` | ORCA 出力中の遮蔽テンソルから 1D スキャン、2D 等高線平面、3D ICSS Cube を作成。 | `pyvista`, `matplotlib` |
| 静電ポテンシャル (ESP) を電子密度等値面上にカラーマッピングしたい | [**Mapped Cube Viewer**](./Plugin-Mapped-Cube-Viewer-JP) | `mapped_cube_viewer` | 2つの Cube ファイルから、電子密度等の等値面上に静電ポテンシャルをカラーマップ。 | `pyvista`, `numpy` |
| 結合臨界点、ボンドパス、QTAIM 電荷を求めたい（AIM 解析） | [**QTAIM Analyzer**](./Plugin-QTAIM-Analyzer-JP) | `qtaim_analyzer` | ORCA や Gaussian の `.wfn`/`.wfx` から、結合・環・かごの臨界点の 3D 表示、ρ と ∇²ρ の 2D マップ、原子電荷と非局在化指標。 | `matplotlib` |
| Multiwfn の解析（ELF、結合次数、電荷など）を MoleditPy から実行したい | [**Multiwfn Console**](./Plugin-Multiwfn-Console-JP) | `multiwfn_console` | インストール済みの Multiwfn のメニューを検索できるツリーで表示し、コンソールで実行。手順をレシピに保存し、出力ファイルを開けます。 | Multiwfn（別途インストール） |
| 最大4つの Cube ファイル（軌道・密度等）を 3D 空間で並列・重ね合わせ比較したい | [**Orbital Comparator**](./Plugin-Orbital-Comparator-JP) | `orbital_comparator` | 最大4つの Cube を個別の等値面・カラー・透過度で同時に 3D 比較表示。 | `pyvista`, `numpy` |
| $^1\text{H}$ および $^{13}\text{C}$ の NMR 化学シフトを予測したい | [**NMR Predictor (nmrshiftdb2)**](./Plugin-NMR-Predictor-nmrshiftdb2-JP) | `nmr_predictor_nmrshiftdb2` | 同梱の nmrshiftdb2 データから $^1\text{H}$ および $^{13}\text{C}$ の化学シフトを推定し、スペクトルを表示。 | 標準機能 |
| HSQC・HMBC・COSY・NOESY の相関ピークを予測したい | [**NMR 2D Predictor (nmrshiftdb2)**](./Plugin-NMR-2D-Predictor-nmrshiftdb2-JP) | `nmr_2d_predictor_nmrshiftdb2` | 3D 構造または配座アンサンブルから相関を求め、ピークの両原子を 3D 画面で強調。 | 標準機能 |
| マススペクトルの分子イオンピーク・同位体パターンをシミュレーションしたい | [**MS Spectrum Simulation Neo**](./Plugin-MS-Spectrum-Simulation-Neo-JP) | `ms_spectrum_simulation_neo` | 分子イオン同位体ピーク分布シミュレーション（ガウス拡がり、拡大縮小、CSV 出力。開裂は非対応）。 | 標準機能 |
| 分子の点群対称性 (Schoenflies 記号) を判定し、対称化座標を得たい | [**Symmetry Analyzer**](./Plugin-Symmetry-Analyzer-JP) | `symmetry_analyzer` | 分子の点群対称性（$C_{2v}$, $D_{3h}$ 等）を同定し、構造を対称化。 | `pymatgen` |
| 複数の 3D 配座を重ね合わせて RMSD を計算したい | [**Molecule Comparator**](./Plugin-Molecule-Comparator-JP) | `molecule_comparator` | 複数の分子構造を 3D 空間で重ね合わせ、RMSD を計算して色分け比較。 | 標準機能 |

---

### 8. スパコン・HPC ジョブ管理
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| リモートクラスタへ SSH 経由でジョブ投入し、キュー監視や結果回収を行いたい | [**Job Manager**](./Plugin-Job-Manager-JP) | `job_manager` | SSH 経由でのリモートクラスタ（SLURM/PBS/SGE/LSF）およびローカルジョブ管理。ORCA, Gaussian, CP2K, GAMESS, MOPAC, NWChem, Psi4, PySCF, QE, VASP, xTB の実行コマンドをプリセット。ジョブ依存チェーン対応。 | 標準機能 |

---

### 9. レンダリング・スタイル・レイトレーシング (Blender / POV-Ray)
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| PBR シェーディング、陰影 (SSAO)、輪郭線、被写界深度を設定したい | [**Advanced Rendering**](./Plugin-Advanced-Rendering-JP) | `advanced_rendering` | PBR 質感、半透明デプスピーリング、SSAO、輪郭線描画などの高品位設定。 | `pyvista` |
| プレゼン用に特定の原子だけを任意の色でハイライトしたい | [**Atom Colorizer**](./Plugin-Atom-Colorizer-JP) | `atom_colorizer` | 3D ビューで原子を選択し、任意の色（RGB）を適用。 | 標準機能 |
| 特定の結合をハイライトしたい | [**Bond Colorizer**](./Plugin-Bond-Colorizer-JP) | `bond_colorizer` | 結合インデックスまたは原子ペアを指定して結合色を変更。 | 標準機能 |
| 分子の周りに半透明のファンデルワールス表面を重ねて表示したい | [**VDW Radii Overlay**](./Plugin-VDW-Radii-Overlay-JP) | `vdw_radii_overlay` | ファンデルワールス半径に基づく結合球表面を半透明オーバーレイ表示。 | `pyvista` |
| 双極子モーメントなどの物理ベクトルを矢印で 3D 表示したい | [**Vector Viewer**](./Plugin-Vector-Viewer-JP) | `vector_viewer` | 大きさや向きを任意に指定した 3D ベクトル矢印を描画。 | `pyvista` |
| カメラを主軸 ($+X, -X, +Z$ 等) に正確に揃えたり、視点を保存したい | [**Camera Position Setter**](./Plugin-Camera-Position-Setter-JP) | `camera_position_setter` | 直交軸視点スナップ、精密なアジマス/エレベーション指定、視点位置のブックマーク。 | `pyvista` |
| デモ画面用に分子を 3D ビューで自動回転させ続けたい | [**Auto Rotator**](./Plugin-Auto-Rotator-JP) | `auto_rotator` | 指定した座標軸周りにカメラを連続回転させる展示用ターンテーブルモード。 | `pyvista` |
| 背景透過の超高解像度 (4K/8K) 論文用 PNG 画像を出力したい | [**High Resolution Imager**](./Plugin-High-Resolution-Imager-JP) | `high_res_imager` | 2K, 4K, 8K および背景透過指定が可能な高 DPI スクリーンショット出力。 | `pyvista` |
| 複数フレームの XYZ (MD トラジェクトリ) からアニメーション GIF を作成したい | [**Animated XYZ Giffer**](./Plugin-Animated-XYZ-Giffer-JP) | `animated_xyz_giffer` | 複数フレームのトラジェクトリ再生とスライダー操作、アニメーション GIF 保存。 | `Pillow` |
| PowerPoint のスライドに、回転できる 3D モデルとして構造を貼りたい | [**Paste 3D to PowerPoint**](./Plugin-Paste-3D-to-PowerPoint-JP) | `paste_3d_to_powerpoint` | 3D 表示（分子・結晶・軌道）を PowerPoint の 3D モデルとしてコピー。ターンテーブルを付ければ回転。クリップボードへのコピーは Windows のみ、他の OS は `.glb` 書き出し。 | `pyvista` |
| 3D 表示を Blender や Web ビューアーなどで使える glTF モデルとして保存したい | [**glTF Exporter**](./Plugin-glTF-Exporter-JP) | `gltf_exporter` | 3D 表示（分子・結晶・軌道）を色・透明度・カメラ付きで `.glb` または `.gltf` に書き出し。 | `pyvista` |
| 分子が 360 度回転するシームレスなループ GIF を作成したい | [**Rotation Giffer**](./Plugin-Rotation-Giffer-JP) | `rotation_giffer` | カメラを 360 度周回させてシームレスにループするアニメーション GIF を作成。 | `Pillow` |
| Blender で分子の 3D メッシュを自動生成するスクリプトを出力したい | [**Blender Export**](./Plugin-Blender-Export-JP) | `blender_export` | Blender 内で原子球・結合シリンダーを自動構築する Python スクリプト (`bpy`) を生成。 | 標準機能 |
| Blender 用にカートゥーン、ガラス、粘土、ローポリ等のスタイルで出力したい | [**Blender Export Pro**](./Plugin-Blender-Export-Pro-JP) | `blender_export_pro` | カートゥーン、ガラス、クレイ、ローポリなどのスタイル別 3D プレビュー付き Blender スクリプト生成。 | 標準機能 |
| POV-Ray 用のシーンファイルを出力して本格レイトレーシングを行いたい | [**POV-Ray Export**](./Plugin-POV-Ray-Export-JP) | `povray_export` | POV-Ray 用の本格的な光源・マテリアル・カメラ設定を含む `.pov` シーンファイルを出力。 | 標準機能 |

---

### 10. AI 分子アシスタント・連携 (Gemini / ChatGPT / Local / MCP)
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| Google Gemini に分子の性質や合成について質問したい（構造自動送信） | [**Chat with Molecule Neo (Gemini)**](./Plugin-Chat-with-Molecule-Neo-Gemini-JP) | `chat_with_molecule_neo` | 描画中分子の SMILES や物性を自動注入して Google Gemini と対話するチャット機能。 | `google-genai` |
| OpenAI ChatGPT に分子について質問したい（構造自動送信） | [**Chat with Molecule Neo (ChatGPT)**](./Plugin-Chat-with-Molecule-Neo-ChatGPT-JP) | `chat_with_molecule_neo_chatgpt` | OpenAI API を用いて分子構造コンテキストを自動送信する対話型 AI チャット。 | `openai` |
| オフライン・完全非公開のローカル LLM (Ollama 等) と対話したい | [**Chat with Molecule Neo (Local)**](./Plugin-Chat-with-Molecule-Neo-Local-JP) | `chat_with_molecule_neo_local` | Ollama や LM Studio などのローカル OpenAI 互換サーバーと通信する完全プライベート AI。 | `openai` |
| Claude Desktop や外部 AI エージェントから MoleditPy を操作したい | [**MCP Server**](./Plugin-MCP-Server-JP) | `mcp_server` | Model Context Protocol サーバーを常駐させ、Claude Desktop 等から構造の読み書きを可能に。 | 標準機能 |

---

### 11. アプリケーションユーティリティ・設定・スクリプト
| やりたいこと | おすすめプラグイン | プラグイン ID | 主な機能と実装 | 必要な依存・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 公式レジストリからプラグインを検索・ワンクリック追加・更新したい | [**Plugin Installer**](./Plugin-Plugin-Installer-JP) | `plugin_installer` | 公式レジストリに接続し、プラグインの検索・新規導入・一括更新を行うストア画面。 | 標準機能 |
| 配色や表示設定のプリセットを保存・切り替えたい | [**Settings Saver**](./Plugin-Settings-Saver-JP) | `settings_saver` | 表示設定や配色プロファイルの保存・インポート・エクスポート管理。 | 標準機能 |
| プロジェクトファイル (`.pmeprj`) に保存日時やユーザー名などのメタデータを記録したい | [**Metadata Saver**](./Plugin-Metadata-Saver-JP) | `metadata_saver` | 保存フックによりタイムスタンプ、ユーザー名、OS、ファイルパスをプロジェクト内に保存。 | 標準機能 |
| アプリ実行中の Python REPL を起動して内部変数 (`mw`, `mol`) を操作したい | [**Python Console**](./Plugin-Python-Console-JP) | `console` | アプリケーションの MainWindow (`mw`) や分子オブジェクト (`mol`) に直接アクセス可能な Python REPL。 | 標準機能 |

---

### 12. 分子動力学（GROMACS / LAMMPS / OpenMM）
| やりたいこと | おすすめプラグイン | プラグインID | 主な機能・実装 | 要件・備考 |
| :--- | :--- | :--- | :--- | :--- |
| 周期ボックスを作りたい（分子の充填、水とイオンによる溶媒和） | [**MD System Builder**](./Plugin-MD-System-Builder-JP) | `md_system_builder` | セル、充填、イオンを含む溶媒和、セルの編集を 1 つのドックパネルで行います。 | 追加不要 |
| PDB ファイルのタンパク質を MD 用に準備したい | [**MD System Builder**](./Plugin-MD-System-Builder-JP) | `md_system_builder` | **Prepare Protein**：Amber ff14SB 用に水素、ヒスチジンの状態、ジスルフィド、末端を整え、正味電荷を報告します。 | 追加不要 |
| 小分子やタンパク質に力場パラメータを割り当てたい | [**Force Field Builder**](./Plugin-Force-Field-Builder-JP) | `force_field_builder` | 同梱の OpenFF Sage 2.3.0（内蔵 SMIRNOFF エンジン）と Amber ff14SB。GROMACS、OpenMM、LAMMPS、`moleditpy-mdff` を書き出します。 | 追加不要。任意で `openff-toolkit`、`openmmforcefields`、`acpype`、AmberTools、`xtb` |
| GROMACS の入力一式（`.gro`/`.top`/`.mdp`）を書き出したい | [**GROMACS Input Generator**](./Plugin-GROMACS-Input-Generator-JP) | `gromacs_input_generator` | エネルギー最小化・平衡化・本計算の `.mdp`、インデックスファイル、実行スクリプトをライブプレビュー付きで書き出します。 | 追加不要 |
| LAMMPS のデータファイルと `in.*` スクリプトを書き出したい | [**LAMMPS Input Generator**](./Plugin-LAMMPS-Input-Generator-JP) | `lammps_input_generator` | データファイルと対応する実行スクリプトを、ライブプレビューと保存前の確認付きで書き出します。 | 追加不要 |
| OpenMM の実行スクリプトを書き出したい | [**OpenMM Script Generator**](./Plugin-OpenMM-Script-Generator-JP) | `openmm_script_generator` | 単独で動く Python スクリプト、ボックス付き PDB、ForceField XML。タンパク質は OpenMM の `amber14-all.xml` を使います。 | 追加不要。実行時のみ OpenMM が必要 |
| タンパク質や大きな溶媒和ボックスを表示し、軌跡を再生したい | [**Large System Viewer**](./Plugin-Large-System-Viewer-JP) | `large_system_viewer` | **Large System (Fast)** 3D スタイル、リボン表示、複数フレームの PDB / GRO / XYZ / SDF の再生。 | MoleditPy を pip でインストールしていること |
| GROMACS の XTC / TRR や DCD の軌跡を再生したい | [**MD Trajectory Viewer**](./Plugin-MD-Trajectory-Viewer-JP) | `md_trajectory_viewer` | 軌跡を GRO または PDB の構造と組み合わせて Large System Viewer で開きます。GROMACS も MDAnalysis も不要。 | Large System Viewer 0.6.0 以降 |
| MD の軌跡を解析したい（RDF、MSD、RMSD、密度） | [**Trajectory Analysis**](./Plugin-Trajectory-Analysis-JP) | `trajectory_analysis` | RDF、MSD と拡散係数、RMSD/RMSF、回転半径、密度プロファイル、フレームごとのエネルギー。CSV と PNG に書き出し。 | 追加不要。任意で `matplotlib` |

---

## プラグインのインストールと管理

- **プラグインマネージャー**: MoleditPy の **Plugin** $\rightarrow$ **Plugin Manager...** から、インストール済みのプラグインの有効/無効化や検索バーによる絞り込みが可能です。
- **プラグインインストーラー**: 未インストールのプラグインは、[**Plugin Installer**](./Plugin-Plugin-Installer-JP) (`plugin_installer`) を利用してワンクリックで公式レジストリから導入できます。
- 詳細な管理方法については本体 Wiki の [プラグインの使い方](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins-JP) をご覧ください。
