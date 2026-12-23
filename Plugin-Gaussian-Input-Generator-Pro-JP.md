# Plugin: Gaussian Input Generator Pro（日本語）

**Gaussian Input Generator Pro** は Gaussian 16 の `.gjf`/`.com` 入力ファイルを1つのダイアログで作成します — Link 0 コマンド、ルートセクション、座標、テール入力、任意で連結する `--Link1--` ジョブまで、直接編集可能なライブプレビューと、既存入力の対応する条件・構造を回収する機能を備えます。フォームで表せない命令も原文全体を保持します。

> [!WARNING]
> **v2.5.5 以前をお使いの方は v2.5.6 へ更新してください。** 以前のバージョンでは、表示や読み込んだ内容と違う計算の入力がメッセージなしで書かれることがありました。**Builder ▸ Apply** は拘束の行を空行なしで基底関数の後ろに置き、スキャンの後の一点計算をスキャンに変え、`method/basis//method/basis` の構造側の手法を落としていました。読めないスキャンの刻みは 10 x 0.10 になり、10 を超える電荷と多重度は切り捨てられ、ONIOM の層は編集後も古い原子番号のまま残り、**Reset/Refresh** は読み込んだファイルの固定コード、原子の属性、`%cpu` を失っていました。このように作った入力を確認してください。
>
> **v2.5.4 以前をお使いの方は v2.5.5 へ更新してください。** 以前のバージョンでは、次の場合にエラーなしで誤った入力が書き出されることがありました。
> - **ダイアログを開いたまま分子を変更した場合**（3D ビューで原子を動かすなど）に、変更前の構造が書き出されていました。
> - **電荷の自動設定**: スーパーセルに 1 個分の電荷しか付かない、または 3D 表示後に電荷が 0 になっていました。
> - **CIF ファイル**: 磁気構造の CIF は非対称単位だけが読まれ、元素記号の列がない `HO1` や `CD1` というラベルはホルミウムやカドミウムと読まれ、読めない行は無視されていました。
> - **3D ビューに表示した結晶**が、ダイアログを開き直すと真空箱の中のクラスターとして扱われていました。
> - **基本単位格子への変換**で、最大 0.1 Å の実際の歪みが消えていました。
> 
> 該当する入力は作り直してください。
>
> 2.5.4 より前のバージョンは、ICSD の CIF ファイルをエラーなしで誤って読み込んでいました。ICSD は 0 を `.` と書くため、そのサイトが捨てられ、原点や座標面上の原子がすべて消えていました（KMnF3 が K 1 個になる）。また、`Wat` というラベルのサイトが酸素ではなくタングステンとして読まれていました。古いバージョンで ICSD の CIF から入力を作った場合は、2.5.4 以降で CIF を読み直して入力を作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gaussian_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_gaussian_input_generator_pro) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Export ▸ Gaussian Input...` |
| 追加の依存関係 | PySide6, RDKit（いずれもホストアプリから既に提供されています） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要

メインダイアログのタイトルは "Gaussian Input Generator Pro" にバージョン番号が続く形で、上から下まで1つの連続したフォームとして構成されています。実際の `#` ルートラインは、独立した **Route Builder** サブダイアログを通じて対話的に組み立てます。

-----

## 2. メインダイアログ

| セクション | 内容 |
| :--- | :--- |
| **Preset Management** | プリセットのドロップダウン、`Save New...`、`Delete` — ダイアログ全体の状態を保存します。 |
| **Title** | 自由記述のタイトル/コメント行。 |
| **Link 0 Commands** | `%nprocshared`（**Auto** ボタン付き）、`%mem` の値と単位（**Auto** 付き）、`%chk`（保存ファイル名から自動命名）、任意の `%oldchk`。**Use Job Manager relay tag** チェックボックスを使うと、`%oldchk` にリテラルなファイル名の代わりに編集可能なタグ（既定値 `[prevfile:.chk]`）を入れられます — 入力を提出する際に [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) プラグインがこれを、選択したジョブの実際のチェックポイントに解決します。**Save as Default** でタグ文字列を新規ドキュメント用の既定値として保存できます。 |
| **Route Section (#)** | 直接編集可能なルートテキスト、または **Builder...** ボタン（§3）で組み立てます。 |
| **Molecular Specification** | 電荷と多重度。 |
| **Coordinate Format** | 直交座標（XYZ）、Gaussian Z-マトリックス、または `Variables:` セクション付きの Z-マトリックス。 |
| **Tail / Additional Input** | 座標ブロックの後に続く任意の内容を書く自由記述エリアと、**Insert** テンプレートピッカー：ModRedundant Freeze/Scan、Basis Set（`Gen`）、ECP（`GenECP`）、NBO Analysis（`$NBO`）、Link1 のスタブ、Connectivity。 |
| **ONIOM** | メインジョブ用の2層または3層 ONIOM で、設定欄の一番下、Link1 ジョブの直前にあります。**Assign Layers...** で High 層を選ぶダイアログが開きます。High 層はルートの手法/基底で計算するモデル系で、通常は QM 領域です。MM 側を選ぶのではありません。選ばなかった原子はすべて Low 層になります（既定は `UFF`）。UFF の原子タイプは Gaussian が割り当てますが、Amber は原子タイプが必須で、このプラグインは書き出しません。Medium 層の手法を入力すると3層になり、ダイアログの **Assign to** で Medium も選べます。ピッキングと High/Med ラベルは、ダイアログを開いている間だけ有効です。クリックでつながる分子全体（Move Group）または原子1つ（Move Selected Atoms）を追加・解除します。**Box Selection: ON** にすると、矩形をドラッグして中の原子をまとめて選択中の層に追加できます（Molecule モードではその分子全体）。**Color by Layer** で 3D ビューを色分けし（High 赤、Medium 橙、Low 青）、**Reset Colors** で色を戻します。`ONIOM(High[:Medium]:Low)[=オプション]`、マニュアルの順番どおりの3組または6組の電荷・多重度、全座標行の `H`/`M`/`L`、各層境界の下位層原子への H リンク原子を書き出します。直交座標が必要で、PBC やチェックポイント座標とは併用できません。ONIOM 入力を読み込むと、これらの設定がすべて戻ります。 |
| **Additional Job (`--Link1--`)** | Job 2 のルート、Tail、座標の取得元を指定します。Checkpoint 選択時は必要に応じて `Geom=Check` を追加し、明示された `Geom=Check` / `Geom=AllCheck` は取得元の選択より優先します。Job 1 の Opt 後に座標をコピーすると初期構造を使うため警告します。 |
| **Periodic Boundary Conditions** | 「Periodic job (PBC keyword + translation vectors)」チェックボックス。オンにすると周期構造パネルが現れ、現在の分子（3方向すべて周期的な `moleditpy_cell` の記録があればその単位胞、なければ真空ボックス）、CIF ファイル、CIF Viewer パネル、または手入力の単位胞から単位胞を作り、必要ならスーパーセルに展開します。ルートに `PBC` を、原子の後に並進ベクトルの `TV` 行を書き出します。10,000原子を超える単位胞は、巨大な入力を書かずにメッセージで止めます。 |
| **Input Preview** | 完全な `.gjf` を直接編集可能な形でライブ表示します。**Reset/Refresh Preview** ボタンとグローバルな **Auto Suffix** チェックボックスがあります。 |

ダイアログ右上に **Load Input File...**、下部には **Close** と **Save Gaussian Input File...** があります。自動命名のチェックポイントのみ保存名に合わせ、明示指定・読み込み済みの名前は保持します。Job Manager がある場合は **Submit to Cluster...** も表示されます。

-----

## 3. Route Builder

**Builder...** をクリックすると "Gaussian Route Builder" というタブ付きダイアログが開き、下部にライブの **Route Preview** ストリップがあります。既存のルートに対してビルダーを再度開くと、その内容が各タブのコントロールに再度パースされます。対応するコントロールがないキーワードやオプション（`Temperature=`、`Counterpoise=`、`Pseudo=Read`、`Opt=(QST2)`、`SCF=(MaxCycle=...)` など）はそのまま引き継がれ、ジョブキーワードのないルートは一点計算のまま保たれます。

### 3.1 Job Type

SP, Opt, Freq, Opt+Freq, TS, Scan, IRC, Stability — 選択するとそれぞれ専用のオプショングループ（**Optimization Options**、**Freq Options**、CalcFC や MaxPoints を含む **IRC Options**）が表示されます。 IRC は、ルートに力の定数の別の取得元がない限り `CalcFC` 付きで書きます（2.5.6）。

### 3.2 Method/Basis

- **DFT:** B3LYP, B3PW91, PBE1PBE (PBE0), PBEPBE, BLYP, BP86, CAM-B3LYP, ωB97XD, ωB97X, ωB97, M062X, M06, M06L, M06HF, APFD, B97D3, TPSSTPSS, MN15, MN15L, BHandHLYP, HSEH1PBE, LC-ωPBE, O3LYP, X3LYP
- **Double Hybrid:** B2PLYP, mPW2PLYP, B2PLYPD3
- **Wavefunction:** MP2, MP3, MP4, MP4(SDQ), MP4(SDTQ), CCSD, CCSD(T), QCISD, QCISD(T), CISD, CID
- **HF:** HF, ROHF, UHF
- **Semi-empirical:** AM1, PM3, PM6, PM7, ZINDO
- **Basis sets:** Pople 6-31G(d) 系、Dunning cc-pVxZ/aug-cc-pVxZ、Karlsruhe def2 系、ECP/Gen オプション（LanL2DZ, LanL2MB, SDD, SDDAll, Gen, GenECP）

### 3.3 Solvation/Dispersion

Gaussian の溶媒名リスト全体を伴う SCRF モデル（PCM, CPCM, SMD, IEFPCM, Dipole）、および分散補正（GD2, GD3, GD3BJ, PFD）。Dipole には空洞半径の入力欄があります（2.5.6）。

### 3.4 TD-DFT

過去のリリースで Properties から分離された独自のタブ：ステート数、Singlets/Triplets/50-50、Root。

### 3.5 Properties

Population 解析（`Pop=NBO`/NBORead/NBO6/NBO6Read/NBO7/NBO7Read/Hirshfeld/MK/CHelpG/Reg/Full）、`Density=Current`、Symmetry（Loose/NoSymm）、積分グリッド（FineGrid/UltraFine/SuperFine）、`NMR=GIAO`、Polar、`Output=WFN/WFX`、`SCF=(XQC,Tight)`、`Guess=Mix/Read`。

### 3.6 Constraints/Scan

MoleditPy の3Dビューアで2、3、または4個の原子をクリックして（それぞれ距離/角度/二面角に対応）構築する ModRedundant の freeze/scan 行テーブル。各行には steps/step-size フィールド付きの Scan チェックボックスがあります。行の編集や削除は Tail の ModRedundant 行と自動的に同期され、拘束または scan 行が1つでも存在すると `Opt=ModRedundant` がルートに追加されます。

-----

## 4. 典型的なワークフロー

1. 分子を読み込み、`Export ▸ Gaussian Input...` を開く。
2. Link 0 のリソースを設定する（または **Auto**）。**Builder...** で Job Type、Method/Basis、Solvation/Dispersion、TD-DFT、Properties、必要な Constraints/Scan を設定する。
3. 必要に応じて **Additional Job (Link1)** を有効にして連結計算を行う（例：ジョブ1で Opt、ジョブ2でチェックポイントを読み込んで Freq）。
4. Input Preview を確認する（直接編集可能なので、直前の微調整もできます）。
5. **Save Gaussian Input File...** を実行する — 自動命名の `%chk` のみ保存名に合わせます。クラスタに投げる場合は **Submit to Cluster...** を使います。

-----

## 5. 入力の保持と計算条件

既存入力は Preview に原文のまま表示します。直接編集したテキストが優先され、**Recover Conditions from Text** は原文を再生成せず対応項目を回収します。**Reset/Refresh Preview** を明示した場合だけ設定と表示構造から再生成します。フォームで扱えない命令は、この操作で失われる場合があります。原文が必要な場合だけ `.pmeprj` に `input_text` を保存します。**Reset/Refresh** は、設定から書き直せない内容を示して先に確認します（2.5.6）。

Bohr 指定の再生成でも物理的な構造と ghost atom を保持します。直線状の参照で内部座標が未定義になる場合は NaN を書かず Cartesian 表示へフォールバックします。

`Geom=Check` では座標、`Geom=AllCheck` ではタイトル・電荷／多重度・座標を省略します。Link1 は Job 1 のチェックポイントを引き継ぎ、`%oldchk` を再適用しません。TS 選択は `NoEigenTest` を自動追加しません。

生成した入力の電荷・多重度、CPU数・メモリ値、Save Asで決まった自動参照名もプロジェクト再読込で保持します。保存済みテキストの復元だけでは、プロジェクトの分子を置き換えません。極端に大きな整数は原文に残し、Qtの範囲を超える値をウィジェットへ渡しません。入力ファイルの保存に失敗した場合は既存ファイルを保持します。文書切替後も未保存の旧入力ウィンドウが残る場合は、旧入力を独立させ、新プロジェクトへ編集が混ざることを防ぎます。

## 6. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — ORCA 向けの同等のジェネレーター
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)

-----

*このページは **Gaussian Input Generator Pro v2.5.6** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
