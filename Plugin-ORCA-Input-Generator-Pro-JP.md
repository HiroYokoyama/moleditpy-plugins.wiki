# Plugin: ORCA Input Generator Pro（日本語）

**ORCA Input Generator Pro** は、同梱の「ORCA Input Generator」系プラグインの後継にあたる高機能版です。ルートライン、リソース指定、座標、ブロック、拘束/スキャン、さらには2つ目の `$new_job` まで、ORCA の `.inp` ファイル一式を1つのダイアログでライブプレビューしながら作成でき、既存の `.inp` を読み込んでダイアログに再展開（ラウンドトリップ）することもできます。

> [!WARNING]
> **v4.4.3 以前をお使いの方は v4.4.4 へ更新してください。** 次の入力を確認し、該当するジョブは計算し直してください。相対論（ZORA、DKH、X2C）と RIJCOSX を併用したジョブに、相対論用ではない補助基底 `Def2/J` が付いていました。TPSS 以外の汎関数での FOD 解析が、TPSS 用の温度で行われていました。Search タブで UKS を選ぶと `BrokenSym 1,1` が書かれていました。汎関数名を入力している途中で、TD-DFT や ALPB の設定が外れることがありました。手書きの `%tddft` や拘束のブロックが、違う内容で読み戻されることもありました。
>
> **v4.4.2 以前をお使いの方は v4.4.3 へ更新してください。** 以前のバージョンでは、設定と異なる入力がメッセージなしで書き出されることがありました。ブロックの 1 行目の設定が消えること（下に行が続く `%cpcm smd true` が SMD のジョブでなくなる）、ダイアログを開いたまま変更した分子が変更前の原子と電荷で保存されること、負の ONIOM 全電荷が開き直すと 0 になること、Keyword Builder の一覧にない溶媒に `CPCM(Water)` が並んで書かれることです。該当する入力を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_orca_input_generator_pro`](https://github.com/HiroYokoyama/moleditpy_orca_input_generator_pro) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Export ▸ ORCA Input...`（`add_export_action` で登録） |
| 追加の依存関係 | PySide6, RDKit, NumPy |

インストール方法については [Official Plugins](./Official-Plugins-JP) と [Using Plugins](https://github.com/HiroYokoyama/python_molecular_editor/wiki/Using-Plugins-JP) を参照してください。

-----

## 1. 概要

ORCA の入力フォーマットは、ルートライン、リソース宣言、分子指定、座標ブロック、そして任意個数の `%block ... end` セクションを1つのファイルにまとめたものです。複数ステップのジョブでは、これに加えて1つ以上の `$new_job` 区切りのサブジョブが続きます。ORCA Input Generator Pro はこれらすべてを1つのスクロール可能なダイアログとして提供し、下部の **Input Preview** ペインに生成されるテキストを常時ライブ表示するため、保存する内容を推測に頼る必要がありません。

-----

## 2. メインダイアログ

`Export ▸ ORCA Input...` を開くと、上から順に以下のセクションを持つ1つのウィンドウが表示されます。

| セクション | 内容 |
| :--- | :--- |
| **Preset Management** | `Save New...` / `Delete` ボタンと保存済みプリセットのドロップダウン — ルートライン、リソース、ブロックなど、ダイアログ全体の状態を保存・復元します。 |
| **Comment (#)** | `.inp` の先頭に書き込まれる自由記述のコメント行。 |
| **Resources (`%pal`, `%maxcore`)** | プロセス数とコアあたりのメモリ（MB）を指定するフィールドで、それぞれ推奨値を自動入力する **Auto** ボタンがあります。 |
| **Simple Input Line (`!`)** | ORCA のルートライン — 直接編集するか、**Builder...** ボタン（[§3](#3-キーワードビルダー) を参照）から対話的に組み立てます。 |
| **Molecular Specification** | 電荷とスピン多重度のフィールド。 |
| **Coordinate Format** | 座標ブロックの書式（例：プレーンな xyz）を選択します。「XYZ File (xyzfile)」を選ぶと **Use Job Manager relay tag** チェックボックスが現れ、ファイル名にリテラルな名前の代わりに編集可能なタグ（既定値 `[prevfile:.xyz]`）を入れられます — 入力を提出する際に [Job Manager](https://github.com/HiroYokoyama/moleditpy_job_manager) プラグインがこれを、選択したジョブの実際の座標ファイルに解決します。**Save as Default** でタグ文字列を新規ドキュメント用の既定値として保存できます。 |
| **Advanced Blocks** | 一部のブロックは座標ブロックより前に、それ以外は後に置く必要があるため、生のブロックエディタが **Pre-Coord** と **Post-Coord** の2つのタブに分かれています。v4.4.0 からブロックテンプレート一覧はキーワードビルダーの **Blocks** タブへ統合され、Apply 時にメインダイアログへ同期されます。 |
| **ONIOM (QM/QM2)** | 2層の減算型 ONIOM で、設定欄の一番下、Second Job の直前にあります。**Assign QM Region...** で QM 領域（高レベル側）を選ぶダイアログが開きます。選ぶのは QM 側で、MM/QM2 側ではありません。選ばなかった原子はすべて QM2 で計算されます。3D ビューでのピッキングと「QM」ラベルは、このダイアログを開いている間だけ有効です。*Molecule* モードではクリックした原子がつながる分子全体を、*Atom* モードでは原子1つを追加・解除します（Move Group / Move Selected Atoms と同じ動作）。選択は積み重なり、**Clear** で空にします。**Box Selection: ON** にすると、矩形をドラッグして中の原子をまとめて追加できます（*Molecule* モードではその分子全体。Move Selected Atoms と同じ操作）。0始まりの番号を直接入力することもできます。**Color by Layer** で 3D ビューを色分けし（QM 赤、QM2 青）、以後のピッキングにも追従します。**Reset Colors** で色を戻します。QM2 法は `QM/XTB`、`QM/HF-3C`、`QM/PM3` など、またはカスタムの `QM/QM2`（`QM2CUSTOMMETHOD` と `QM2CUSTOMBASIS`）から選びます。ORCA 6.1 マニュアルの形式どおり、`QM/...` キーワードと、`QMAtoms {0:1 3:8} end`、`Charge_Total`、`Mult_Total` を含む `%qmmm` ブロックを書き出します。ONIOM 有効時、上の電荷・多重度は QM 領域のものです。系全体の値は ONIOM を最初に有効にしたときに上の値から引き継ぎます。振動計算には `NumFreq` を使ってください。 |
| **Second Job (`$new_job`)** | ORCA の複合マルチジョブ構文用の、完全に独立したミニフォーム — 独自のリソース/`%maxcore`、独自の Simple Input Line、独自の Coordinates グループ、独自の任意 `%` ブロックを持ちます。ジョブ2が `* xyzfile` でジョブ1の構造を読み、ファイル名が空欄の場合は、ORCA がその構造を書き出す名前（保存した `.inp` の名前に `.xyz`）を使います。 |
| **Input Preview** | 完全な `.inp` テキストを直接編集できます。読み込み・直接編集した原文を優先し、**Reset/Refresh Preview** を押した場合に設定と表示構造から再生成します。 |

ダイアログ右上に **Load Input File...**、下部には **Close** と **Save ORCA Input File...** があり、Job Manager がある場合は **Submit to Cluster...** も表示されます。読み込みでは対応する Job 1 の条件と構造を回収し、フォームで表現できない命令も含めた原文全体を編集可能な状態で保持します。

-----

## 3. キーワードビルダー

Simple Input Line の **Builder...** をクリックすると、`!` ルートラインと `%` ブロックを部品ごとに組み立てるタブ付きサブダイアログが開きます。上部には **ORCA バージョンセレクタ**（`ORCA 7` / `6` / `5` / `4`、既定は `7`）、下部には組み立て中の行を表示する **Keyword Preview** ストリップがあります。選択バージョンで未対応のキーワードやブロックテンプレートはグレー表示・対応範囲ラベル付きになり、バージョン切替時も既存のルートキーワードは削除されずに保持されます。v4.4.2 からは、グローバル設定（ORCA バージョン、Auto Suffix）は変更の都度ではなくメインダイアログを閉じるときに一度だけ `settings.json` へ保存されます。Apply でルートと Blocks タブの内容がメインダイアログへ書き戻され、Cancel では変更されません。既存のルートのうちビルダーに対応するコントロールがないもの — `D3`、`UKS`、`DefGrid3` などのキーワードや、`MaxIter 500` などの `%` ブロック行 — は削除されずにそのまま引き継がれます。

### 3.1 Job Type

デフォルトが `Single Point Energy (SP)` の **Job Task** ドロップダウンです。

| Job task | ORCA キーワード |
| :--- | :--- |
| Optimization + Freq | `Opt Freq` |
| Optimization Only | `Opt` |
| Optimize H Only | `OptH` |
| Frequency Only | `Freq` |
| Single Point Energy | `SP` |
| NMR | `NMR` |
| Scan (Relaxed Surface) | `Scan` |
| Transition State Opt | `OptTS` |
| Gradient | `Gradient` |
| GOAT (Global Search) | `GOAT` |
| NEB | `NEB`（Nudged Elastic Band） |
| MD | `MD`（Molecular Dynamics） |
| IRC | `IRC`（Intrinsic Reaction Coordinate） |
| EnGrad | `EnGrad`（single point + gradient） |
| NumGrad | `NumGrad`（numerical gradient） |
| ESD(ABS) | 振電吸収（vibronic absorption） |
| ESD(FLUOR) | 振電蛍光（vibronic fluorescence） |

選択内容に応じて、追加のグループボックスが表示されます：Opt 系ジョブ用の **Optimization Options**、Freq 系ジョブ用の **Freq Options**、および Nudged Elastic Band ジョブ用の **NEB Variant** セレクタ（`NEB`、`NEB-CI`、`NEB-TS`、`FAST-NEB-TS`、`LOOSE-NEB-TS`、`TIGHT-NEB-TS`、`ZOOM-NEB`、`ZOOM-NEB-CI`、`ZOOM-NEB-TS`、`NEB-IDPP`）。

### 3.2 Method/Basis

- **Method** ドロップダウン：GGA、ハイブリッド、メタ GGA、メタハイブリッド、二重ハイブリッド汎関数、`3c` 複合法、HF、MP2/RI-MP2、CCSD および CCSD(T)（DLPNO 変種を含む）、多参照法（CASSCF、NEVPT2、MRCI、MR-MP2）をカバーします。
- **Basis set** ドロップダウン（デフォルト `def2-SVP`、オートコンプリート付きで編集可能）：Karlsruhe 系（`def2-SV(P)` から `def2-QZVPP` まで、加えて拡散関数付きの `def2-*PD` と最小拡張の `ma-def2-*` 変種）、Dunning 系（`cc-pVDZ`–`cc-pV5Z` と `aug-cc-pVDZ`–`aug-cc-pV5Z`）、Pople 系（`6-31G` から `6-311++G**` まで）、Jensen 系（`pc-0`–`pc-3`、`aug-pc-1`、`aug-pc-2`）、および NMR 用の `EPR-II`、`EPR-III`、`IGLO-II`、`IGLO-III` にグループ分けされています。明示的相関法（F12）を選ぶと、専用の CABS 補助基底ドロップダウン（例：`cc-pVDZ-F12-CABS`）が表示されます。
- **Auxiliary basis** セレクタ（Def2/J、Def2/JK、F12-CABS）、**relativistic method** セレクタ（`%rel` 経由の ZORA、IORA、DKH2、X2C）、DLPNO 法用の **PNO-control** ドロップダウン（LoosePNO / NormalPNO / TightPNO）。RI-MP2、DLPNO、HFLD、ダブルハイブリッドでは、指定がなければ軌道基底に対応する `/C` 補助基底か `AutoAux` を付けます（4.4.3）。相対論ハミルトニアンでは、`Def2/J` の代わりに `SARC/J`（ZORA、DKH）か `X2C/J` を使います（4.4.4）。
- **SCF Convergence** グループ：SCF 閾値（SloppySCF → ExtremeSCF）、ダンピング（SlowConv / VerySlowConv）、初期推定選択（Default / PModel / Hueckel / HCore / PAtom / MOREAD）、RI/RIJCOSX/COSX トグル、対称性の破れた UKS 用の `%scf BrokenSym n,m` フィールド。

### 3.3 Solvation/Dispersion

暗黙溶媒モデルセレクタ（CPCM または SMD）と溶媒名ドロップダウン、および分散補正ドロップダウン（D2、D3BJ、D3Zero、D4、NL）。

### 3.4 TD-DFT

励起状態のルート数、ターゲットルート（`IRoot`）、三重項状態トグル、TDA トグル、VCD/ROA トグル（`%freq` に書き込まれます）。

### 3.5 Constraints/Scan

MoleditPy の **3D ビューア上で直接原子をクリック**して構築するテーブル（列：Type、Indices、Value、Scan?、Start、End、Steps）— 位置拘束なら原子1個、距離なら2個、角度なら3個、二面角なら4個で、選択した原子はシーン上でリアルタイムにハイライト・ラベル表示されます。**Add Constraint** をクリックすると、現在の選択を1行として追加します。行の **Scan?** チェックボックスをオンにして Start/End/Steps を入力すると、その拘束は緩和面スキャン座標になります — このとき `%geom Scan ... end` ブロックが自動生成され、Job Type も自動的に "Scan (Relaxed Surface)" に切り替わります。

### 3.6 Advanced

プロパティ・出力トグル：NBO、NPA、ChElPG、Hirshfeld/CM5、UCO、UNO、FOD、Polarizability と Hyperpolarizability（`%elprop` として出力）、EPR g テンソルと ZFS（`%eprnmr` として出力）、RI-SOMF(1X) スピン軌道相互作用、NoRI、FrozenCore/NoFrozenCore、LargePrint/MiniPrint/PrintBasis、KeepDens/KeepInts。FOD は、TPSS/def2-TZVP では `! FOD`、他の汎関数では `%scf SmearTemp` として書き、温度は変更できます（4.4.4）。

### 3.7 Blocks・Search

- **Blocks** タブ（v4.4.0–4.4.1）：ORCA 7 テンプレート（`%method (GPU)`、`%moist`、`%dhs`、`GhostFrags` 対応の `%frag`）、ORCA 6 テンプレート（`%goat`、`%docker`、`%solvator`、`%compound`）、さらに `%irc`、`%nbo`、`%symmetry`、`%xtb`、`%vpt2`、`%mecp`、`%conical`、`%eda` を含む全ブロックテンプレート一覧を備え、手編集を上書きせずに Pre-Coord / Post-Coord 欄へ追記します。Job Type で NEB / MD / IRC を選ぶと対応テンプレートが一度だけ自動追記されます。
- **Search** タブ：ORCA 4〜7 の全シンプルキーワードとブロックテンプレートをバージョン対応表示付きで検索できます。

-----

## 4. 典型的なワークフロー

1. MoleditPy で3D構造を作成または読み込む。
2. `Export ▸ ORCA Input...` でメインダイアログを開く。
3. 電荷/多重度、`%pal`/`%maxcore` のリソース、座標フォーマットを設定する。
4. **Builder...** をクリックし、Job Type、Method/Basis、必要に応じて Solvation/Dispersion モデル、TD-DFT 設定、Advanced のプロパティトグルを選択する。
5. 必要なら **Constraints/Scan** タブに切り替え、3D ビューアで原子をクリックして **Add Constraint** し、**Scan?** をチェックして Start/End/Steps を入力し緩和スキャンを設定する。
6. ビルダーを閉じ、**Input Preview** で生成されたルートラインを確認する。
7. 必要な `%blocks` を Advanced Blocks のドロップダウンから挿入し、必要に応じて Pre-Coord/Post-Coord に振り分ける。
8. `Save ORCA Input File...` で保存し、`.inp` を ORCA に渡す。リモートのキューに投げる場合は、Job Manager 経由の **Submit to Cluster...** を使う。

過去のジョブを再編集するには、**Load Input File...** で既存の `.inp`（MoleditPy の外で作成されたものも含む）をダイアログに読み込みます。

-----

## 5. 入力の保持と計算条件

既存入力は Preview に原文のまま表示します。直接編集したテキストが優先され、**Recover Conditions from Text** は原文を再生成せず対応項目を回収します。**Reset/Refresh Preview** を明示した場合だけ設定と表示構造から再生成します。フォームで扱えない命令は、この操作で失われる場合があります。原文が必要な場合だけ `.pmeprj` に `input_text` を保存します。失われるものがあるときは先に確認します。テキストの原子や座標がメインウィンドウと違うときも表示します（4.4.4）。

Bohr 指定の再生成でも物理的な構造と ghost atom を保持します。直線状の参照で内部座標が未定義になる場合は NaN を書かず Cartesian 表示へフォールバックします。

ORCA の初期 Hessian は `%geom Calc_Hess true`、MD は `Initvel` / `Thermostat` / `Run` の構文を使用します。例の原子番号・ファイル名・実行ステップ数は計算対象に合わせて編集してください。

生成した入力の電荷・多重度、CPU数・メモリ値、Save Asで決まった自動参照名もプロジェクト再読込で保持します。保存済みテキストの復元だけでは、プロジェクトの分子を置き換えません。極端に大きな整数は原文に残し、Qtの範囲を超える値をウィジェットへ渡しません。入力ファイルの保存に失敗した場合は既存ファイルを保持します。文書切替後も未保存の旧入力ウィンドウが残る場合は、旧入力を独立させ、新プロジェクトへ編集が混ざることを防ぎます。 外部XYZファイル名も保持します。

## 6. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Plugin: ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP) — この入力から生成される `.out` ファイルの解析
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)

-----

*このページは **ORCA Input Generator Pro v4.4.4** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
