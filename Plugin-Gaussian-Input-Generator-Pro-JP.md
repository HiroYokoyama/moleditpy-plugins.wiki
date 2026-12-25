# Plugin: Gaussian Input Generator Pro（日本語）

**Gaussian Input Generator Pro** は Gaussian 16 の `.gjf`/`.com` 入力ファイルを1つのダイアログで作成します — Link 0 コマンド、ルートセクション、座標、テール入力、任意で連結する `--Link1--` ジョブまで、直接編集可能なライブプレビューと、既存入力の対応する条件・構造を回収する機能を備えます。フォームで表せない命令も原文全体を保持します。ダイアログは上から下まで1つのフォームで、`#` ルートラインは直接入力するか **Route Builder** で組み立てます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gaussian_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gaussian_input_generator_pro) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Gaussian Input...` + `File ▸ Import ▸ Gaussian Input...` + `.gjf`/`.com` のオープナー |
| 追加の依存関係 | PySide6, RDKit（いずれもホストアプリから既に提供されています） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. メインダイアログ

| セクション | 内容 |
| :--- | :--- |
| **Preset Management** | プリセットのドロップダウン、`Save New...`、`Delete` — ダイアログ全体の状態を保存します。 |
| **Title** | 自由記述のタイトル/コメント行。 |
| **Link 0 Commands** | `%nprocshared`（**Auto** ボタン付き）、`%mem` の値と単位（**Auto** 付き）、`%chk`（保存ファイル名から自動命名）、任意の `%oldchk`。**Use Job Manager relay tag** チェックボックスを使うと、`%oldchk` にリテラルなファイル名の代わりに編集可能なタグ（既定値 `[prevfile:.chk]`）を入れられます — 入力を提出する際に [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) プラグインがこれを、選択したジョブの実際のチェックポイントに解決します。**Save as Default** でタグ文字列を新規ドキュメント用の既定値として保存できます。 |
| **Route Section (#)** | 直接編集可能なルートテキスト、または **Builder...** ボタン（§2）で組み立てます。 |
| **Molecular Specification** | 電荷と多重度。 |
| **Coordinate Format** | 直交座標（XYZ）、Gaussian Z-マトリックス、または `Variables:` セクション付きの Z-マトリックス。 |
| **Tail / Additional Input** | 座標ブロックの後に続く任意の内容を書く自由記述エリアと、**Insert** テンプレートピッカー：ModRedundant Freeze/Scan、Basis Set（`Gen`）、ECP（`GenECP`）、NBO Analysis（`$NBO`）、Link1 のスタブ、Connectivity。 |
| **ONIOM** | メインジョブ用の2層または3層 ONIOM で、設定欄の一番下、Link1 ジョブの直前にあります。**Assign Layers...** で High 層を選ぶダイアログが開きます。High 層はルートの手法/基底で計算するモデル系で、通常は QM 領域です。MM 側を選ぶのではありません。選ばなかった原子はすべて Low 層になります（既定は `UFF`）。UFF の原子タイプは Gaussian が割り当てますが、Amber は原子タイプが必須で、このプラグインは書き出しません。Medium 層の手法を入力すると3層になり、ダイアログの **Assign to** で Medium も選べます。ピッキングと High/Med ラベルは、ダイアログを開いている間だけ有効です。クリックでつながる分子全体（Move Group）または原子1つ（Move Selected Atoms）を追加・解除します。**Box Selection: ON** にすると、矩形をドラッグして中の原子をまとめて選択中の層に追加できます（Molecule モードではその分子全体）。**Color by Layer** で 3D ビューを色分けし（High 赤、Medium 橙、Low 青）、**Reset Colors** で色を戻します。`ONIOM(High[:Medium]:Low)[=オプション]`、マニュアルの順番どおりの3組または6組の電荷・多重度、全座標行の `H`/`M`/`L`、各層境界の下位層原子への H リンク原子を書き出します。直交座標が必要で、PBC やチェックポイント座標とは併用できません。ONIOM 入力を読み込むと、これらの設定がすべて戻ります。 |
| **Additional Job (`--Link1--`)** | 「Enable additional Link1 job」チェックボックス。オンにすると2つ目の Route Section と Tail が現れ、Job 2 の座標の取得元を、チェックポイントから読む（`Geom=Check Guess=Read`）か現在の構造のコピーから選びます。`%chk`/`%oldchk` は自動で設定し、Job 2 は Job 1 のチェックポイントを引き継ぎます（`%oldchk` は繰り返しません）。Job 1 の `Opt` 後に座標をコピーすると初期構造を使うため警告します。Checkpoint 選択時は必要に応じて `Geom=Check` を追加し、明示された `Geom=Check` / `Geom=AllCheck` は取得元の選択より優先します。`Geom=Check` は座標を、`Geom=AllCheck` はタイトルと電荷・多重度も省略します。 |
| **Periodic Boundary Conditions** | 「Periodic job (PBC keyword + translation vectors)」チェックボックス。オンにすると周期構造パネルが現れ、現在の分子（3方向すべて周期的な `moleditpy_cell` の記録があればその単位胞、なければ真空ボックス）、CIF ファイル、CIF Viewer パネル、または手入力の単位胞から単位胞を作り、必要ならスーパーセルに展開します。ルートに `PBC` を、原子の後に並進ベクトルの `TV` 行を書き出します。10,000原子を超える単位胞は、巨大な入力を書かずにメッセージで止めます。 |
| **Input Preview** | 完全な `.gjf` を直接編集可能な形でライブ表示します。**Reset/Refresh Preview** ボタンとグローバルな **Auto Suffix** チェックボックスがあります。 |

ダイアログ右上に **Load Input File...** があります。下部は **Close** と **Save Gaussian Input File...** です。自動命名のチェックポイントだけを保存名に合わせ、明示指定や読み込んだ名前は保ちます。[Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) プラグインがある場合は **Submit to Cluster...** も表示され、必要に応じて保存してから Job Manager の投入ウィザードに渡します。

-----

## 2. Route Builder

**Builder...** をクリックすると "Gaussian Route Builder" というタブ付きダイアログが開き、下部にライブの **Route Preview** ストリップがあります。既存のルートに対してビルダーを再度開くと、その内容が各タブのコントロールに再度パースされます。対応するコントロールがないキーワードやオプション（`Temperature=`、`Counterpoise=`、`Pseudo=Read`、`Opt=(QST2)`、`SCF=(MaxCycle=...)` など）はそのまま引き継がれ、ジョブキーワードのないルートは一点計算のまま保たれます。

### 2.1 Job Type

SP, Opt, Freq, Opt+Freq, TS, Scan, IRC, Stability — 選択するとそれぞれ専用のオプショングループ（**Optimization Options**、**Freq Options**、CalcFC や MaxPoints を含む **IRC Options**）が表示されます。IRC は、ルートに力の定数の別の取得元がない限り `CalcFC` 付きで書きます。TS を選んでも `NoEigenTest` は付きません。

### 2.2 Method/Basis

- **DFT:** B3LYP, B3PW91, PBE1PBE (PBE0), PBEPBE, BLYP, BP86, CAM-B3LYP, ωB97XD, ωB97X, ωB97, M062X, M06, M06L, M06HF, APFD, B97D3, TPSSTPSS, MN15, MN15L, BHandHLYP, HSEH1PBE, LC-ωPBE, O3LYP, X3LYP
- **Double Hybrid:** B2PLYP, mPW2PLYP, B2PLYPD3
- **Wavefunction:** MP2, MP3, MP4, MP4(SDQ), MP4(SDTQ), CCSD, CCSD(T), QCISD, QCISD(T), CISD, CID
- **HF:** HF, ROHF, UHF
- **Semi-empirical:** AM1, PM3, PM6, PM7, ZINDO
- **Basis sets:** Pople 6-31G(d) 系、Dunning cc-pVxZ/aug-cc-pVxZ、Karlsruhe def2 系、ECP/Gen オプション（LanL2DZ, LanL2MB, SDD, SDDAll, Gen, GenECP）
- このタブでは、出力レベル（`#P`、`#N`、`#`、`#T`）と、任意の構造の理論レベル（`//`）も指定します。

### 2.3 Solvation/Dispersion

Gaussian の溶媒名リスト全体を伴う SCRF モデル（PCM, CPCM, SMD, IEFPCM, Dipole）、および分散補正（GD2, GD3, GD3BJ, PFD）。Dipole には空洞半径の入力欄があります。

### 2.4 TD-DFT

TD か TDA、ステート数、Singlets/Triplets/50-50、Root を指定します。

### 2.5 Properties

Population 解析（`Pop=NBO`/NBORead/NBO6/NBO6Read/NBO7/NBO7Read/Hirshfeld/MK/CHelpG/Reg/Full）、`Density=Current`、Symmetry（Loose/NoSymm）、積分グリッド（FineGrid/UltraFine/SuperFine）、`NMR=GIAO`、Polar、`Output=WFN/WFX`、`GFInput`、`SCF=(XQC,Tight)`、`Guess=Mix/Read`。

### 2.6 Constraints/Scan

ModRedundant の freeze/scan 行テーブルです。MoleditPy の3Dビューアで原子を1〜4個クリックし（原子、距離、角度、二面角）、**Add Constraint** を押します。各行には steps/step-size フィールド付きの Scan チェックボックスがあります。行の編集や削除は Tail の ModRedundant 行と自動的に同期され、拘束または scan 行が1つでも存在すると `Opt=ModRedundant` がルートに追加されます。

### 2.7 Search

キーワード、手法、基底関数、溶媒、分散補正を、文字列やカテゴリで検索します。**Apply** で選んだ項目を追加します。

-----

## 3. 典型的なワークフロー

1. 分子を読み込み、`File ▸ Export ▸ Gaussian Input...` を開く。
2. Link 0 のリソースを設定する（または **Auto**）。**Builder...** で Job Type、Method/Basis、Solvation/Dispersion、TD-DFT、Properties、必要な Constraints/Scan を設定する。
3. 必要に応じて **Additional Job (Link1)** を有効にして連結計算を行う（例：ジョブ1で Opt、ジョブ2でチェックポイントを読み込んで Freq）。
4. Input Preview を確認する（直接編集可能なので、直前の微調整もできます）。
5. **Save Gaussian Input File...** を実行する — 自動命名の `%chk` のみ保存名に合わせます。クラスタに投げる場合は **Submit to Cluster...** を使います。

-----

## 4. 既存の入力の読み込みと編集

`.gjf` や `.com` は、**Load Input File...**、`File ▸ Import ▸ Gaussian Input...`、`File ▸ Open`、ウィンドウへのドロップで開きます。

- ファイルは Preview に原文のまま表示し、直接編集した内容が優先されます。
- **Recover Conditions from Text** は、テキストを書き換えずに、対応する設定を操作項目に戻します。
- 操作項目と表示中の構造からテキストを作り直すのは **Reset/Refresh Preview** だけです。フォームで書けない命令は失われるため、その内容を示して先に確認します。
- 作り直しても、ゴースト原子と Bohr 単位は保たれます。直線状の参照で Z-matrix が定義できない場合は、直交座標にします。
- ダイアログの設定と、必要な場合はテキストを、プロジェクトに保存します。テキストを復元しても、プロジェクトの分子は置き換わりません。
- 未保存の入力があるウィンドウで別の文書に切り替えると、ウィンドウは新しいプロジェクトから切り離されて残ります。

-----

## 5. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — ORCA 向けの同等のジェネレーター
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)

-----

*このページは **Gaussian Input Generator Pro v2.5.6** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
