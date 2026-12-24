# プラグイン: Quantum ESPRESSO Input Generator

**Quantum ESPRESSO Input Generator** は、分子や結晶構造から [Quantum ESPRESSO](https://www.quantum-espresso.org/) の **pw.x** プログラム用入力ファイルを生成するプラグインです。入力ファイルのリアルタイムプレビュー、擬ポテンシャルファイルの自動マッチング、詳細な物理パラメータ設定を提供します。

> [!WARNING]
> **v0.17.6 以前をお使いの方は v0.17.7 へ更新してください。** `cell_dofree` を入力せずに作ったスラブや 2D 材料の `vc-relax`・`vc-md`（真空層が縮むことがありました）と、`nbnd` を入力していない 18 電子以上の noncollinear のバンドの Workflow（バンド数が不足）は、やり直してください。**Read the charge from the molecule** を使わずに書いたイオンとラジカルの入力、1 元素に複数のファイルがあるフォルダから選ばれた UPF 名、数値として読めない閾値（断りなく既定値になっていました）は確認してください。
>
> **絶縁体や分子のフォノンの Workflow を smearing で実行した方は v0.17.6 へ更新してください。** この場合 ph.x は系を金属として扱い、Born 有効電荷・IR 強度（0 と書かれる）・LO-TO 分裂が得られませんが、以前のバージョンでは何も表示されませんでした。`occupations = fixed` で計算し直してください。
>
> **v0.17.4 以前をお使いの方は v0.17.5 へ更新してください。** 以前のバージョンでは、次の場合にエラーなしで誤った入力が書き出されることがありました。
> - **ダイアログを開いたまま分子を変更した場合**（3D ビューで原子を動かすなど）に、変更前の構造が書き出されていました。
> - **電荷の自動設定**: スーパーセルに 1 個分の電荷しか付かない、または 3D 表示後に電荷が 0 になっていました。
> - **CIF ファイル**: 磁気構造の CIF は非対称単位だけが読まれ、元素記号の列がない `HO1` や `CD1` というラベルはホルミウムやカドミウムと読まれ、読めない行は無視されていました。
> - **3D ビューに表示した結晶**が、ダイアログを開き直すと真空箱の中のクラスターとして扱われていました。
> - **基本単位格子への変換**で、最大 0.1 Å の実際の歪みが消えていました。
> - **`assume_isolated = 'esm'`** が効いていませんでした（pw.x は `esm_bc` の指定がないと ESM を使いません）。`esm_bc = 'bc1'` を書くようになりました。
> 
> 該当する入力は作り直してください。
>
> 0.17.4 より前のバージョンは、ICSD の CIF ファイルをエラーなしで誤って読み込んでいました。ICSD は 0 を `.` と書くため、そのサイトが捨てられ、原点や座標面上の原子がすべて消えていました（KMnF3 が K 1 個になる）。また、`Wat` というラベルのサイトが酸素ではなくタングステンとして読まれていました。古いバージョンで ICSD の CIF から入力を作った場合は、0.17.4 以降で CIF を読み直して入力を作り直してください。 また 0.17.4 より前は、対称性のある結晶の `md` と `vc-md` の入力が pw.x の 2 ステップ目（`checkallsym`）で停止していました。現在は `nosym = .true.` を書き出します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_quantum_espresso_input_generator`](https://github.com/HiroYokoyama/moleditpy_quantum_espresso_input_generator) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ Quantum ESPRESSO Input (pw.x)...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 構造の入力元

以下の4系統の構造入力をサポートしています：

1. **現在の分子 (Current Molecule)**: MoleditPy のエディタ上の分子構造。指定した真空層マージンを持つ直交セルに配置されます。ゴースト原子・ダミー原子（NICS プローブの `Bq`・`H:`、`*`）は除外され、その数が警告に表示されます。平面波コードにはゴースト原子がなく、書き出すと実在の原子として扱われるためです。分子から電荷を読み取る設定はこのソースにのみ適用され、CIF の結晶は中性として書き出されます。分子に3方向すべて周期的な単位胞の記録（`moleditpy_cell`。Cell Editor、MD System Builder、結果解析プラグインが書き込みます）があれば、真空ボックスではなくその単位胞をそのまま使います。分子が引き伸ばされることはなく、単位胞が分子由来であることが概要に表示されます。スラブの記録は使いません（セルは全方向周期として書き出されるため）。新しい入力では、`tot_charge` と、不対電子がある場合の `nspin = 2` を分子から取ります。手で値を設定すると、この自動設定はオフになります（0.18.0）。
2. **CIF ファイル**: ディスク上の `.cif` ファイルを直接読み込み、空間群対称操作を展開して入力構造とします。
3. **CIF Viewer パネル**: MoleditPy の **CIF Viewer** パネルで表示中の結晶構造を再読み込み不要で直接インポートします。
4. **手入力の単位胞 (Manual cell)**: 格子の長さと角度を手で入力し、開いている分子をその格子に配置します。直交座標はそのまま保ち単位胞に折り返すので、動くのは周期像だけです。

スーパーセルは100,000原子までです。

**Slab Builder** プラグインで作成したスラブ構造もシームレスに読み込めるため、表面科学や不均一触媒反応の計算準備に直結します。

-----

## 2. 計算タイプ

`&CONTROL` 内の主要な `calculation` タイプを網羅しています：

- `scf`: 自己無撞着場（SCF）による一点エネルギー計算
- `nscf`: 固定ポテンシャル下の非自己無撞着計算（状態密度計算用）
- `bands`: 指定した k 点パスに沿ったバンド構造計算
- `relax`: 原子位置の構造緩和（`&IONS` ネームリストを出力）
- `vc-relax`: 格子定数および原子位置の構造緩和（`&IONS` および `&CELL` ネームリストを出力）
- `md`: ボーン・オッペンハイマー分子動力学法
- `vc-md`: 格子可変分子動力学法（pw.x がこの計算で受け付ける唯一の `ion_dynamics = 'beeman'` で書き出されます）

`&IONS` や `&CELL` ネームリストは、選択した計算タイプに必要な場合のみ自動的に出力されます。

0.17.0 からは **Workflow** タブで複数ステップの計算を 1 つのジョブとして連結でき、すべての入力ファイルと `run_<prefix>.sh`（`JOB DONE` で終わらない最初のステップで停止）を一括生成できます。任意の事前 `relax`/`vc-relax`（最終のセルと原子位置を後続入力へ自動反映）、Γ 点・分散フォノン（`ph.x`、`q2r.x`、`matdyn.x`、`dynmat.x`）、Setyawan–Curtarolo の高対称 k 経路に沿うバンド構造（`pw.x` bands + `bands.x`）、高密度メッシュの DOS / PDOS（`pw.x` nscf + `dos.x` + `projwfc.x`）に対応し、**Submit to Cluster...** でスクリプト・入力・UPF ファイルをまとめて Job Manager へ渡せます。`vdw_corr = 'grimme-d3'` のフォノンでは、`ph.x` の前に `d3hess.x` を実行し、すべての pw.x 入力に `dftd3_threebody = .false.` を書きます（0.19.0）。Quantum ESPRESSO 7.2 以降が必要です。**Dielectric function** ステップ（0.20.0）は、メッシュの全 k 点を使う nscf 計算（`nosym`、`noinv`）の後に `epsilon.x` を実行します。エネルギー範囲とブロードニングを指定できます。絶縁体や分子では `occupations = fixed` を使い、Quantum ESPRESSO 7.5 以前ではノルム保存型の擬ポテンシャルを使ってください。

1.1.0 からは次の機能があります。

- **Charge density**、**Electrostatic potential**、**HOMO and LUMO at Γ** の各ステップは、`pp.x` で cube ファイルを書きます。スピン分極の計算では、スピン密度とスピンごとの軌道も書きます。
- **Reaction path (neb.x)** は、現在の構造から 2 つ目の構造までの NEB 計算の入力を作ります。2 つ目の構造は、同じ原子を同じ順に並べた CIF か POSCAR、分子では XYZ も使えます。1.1.1 からは開始構造もファイルで指定でき、MoleditPy で構造を開いていなくても作れます。**Optimise first: relax** を選ぶと、両端を先に最適化します。
- **Extra steps** タブでは、ほかの Quantum ESPRESSO プログラムを Workflow の後に実行できます。`@ program.x name` の行がステップの始まりで、その下の行が入力です。**Insert** でテンプレートを挿入できます（ELF、平面平均、STM、ラマン、Hubbard U、TDDFT、EELS、弾道伝導など）。

-----

## 3. 物理設定とネームリスト

### &SYSTEM の設定

- **平面波カットオフ**: 波動関数の運動エネルギーカットオフ（`ecutwfc`）および電荷密度カットオフ（`ecutrho`。通常 Ultrasoft/PAW 向けに `8 × ecutwfc`、Norm-conserving 向けに `4 × ecutwfc` を推奨）の設定
- **占有数とスメアリング**: 絶縁体・孤立分子用の固定占有数、または金属用の各種スメアリング（`smearing = 'gaussian'`, `'marzari-vanderbilt'`, `'methfessel-paxton'`, `'fermi-dirac'`）と `degauss` 値絶縁体や分子のフォノン計算で Born 有効電荷・IR 強度・LO-TO 分裂を得るには固定占有数が必要で、そうでない場合は Workflow タブが警告します（0.17.6）。`assume_isolated = 'makov-payne'` は `ibrav = 1` で書き、立方晶のセルが必要です（0.17.6）。
- **スピンと磁気モーメント**: スピン分極計算（`nspin = 2`）および元素ごとの初期磁化（`starting_magnetization`）
- **DFT 汎関数の上書き**: 擬ポテンシャル内の記述に依存せず `input_dft` を明示指定可能
- **ファンデルワールス補正 (`vdw_corr`)**: Grimme-D2 (`'grimme-d2'`), Grimme-D3 zero damping (`'dft-d3'`), Grimme-D3(BJ) (`'dft-d3bj'`), XDM (`'xdm'`), Tkatchenko-Scheffler (`'ts'`)

### &ELECTRONS の設定

- **収束条件**: 電子収束閾値 `conv_thr`
- **電荷密度ミキシング**: ミキシング比率 `mixing_beta` およびモード（`mixing_mode = 'plain'`, `'TF'`, `'local-TF'`）
- **最大反復回数**: `electron_maxstep`
- **対角化手法**: Davidson 法または共役勾配法

### その他のキーワードとカード（Advanced タブ）

- **ネームリストごとの自由入力**: `&CONTROL`・`&SYSTEM`・`&ELECTRONS`・`&IONS`・`&CELL` それぞれのエディタに `keyword = value` を 1 行ずつ入力できます（カンマで複数指定、`!` 以降はコメント）。値は入力したとおりに書き出されるため、文字列は引用符で囲みます（例: `mixing_mode = 'local-TF'`、`Hubbard_U(1) = 4.0`）。
- **重複しない**: 他のタブが書き出すキーワード（`conv_thr` など）を入力すると、その場で値が置き換えられます。pw.x は同じキーワードが 2 回あると停止するためです。大文字・小文字やインデックス内の空白は区別しません。
- **追加カード**: `HUBBARD`・`CONSTRAINTS`・`OCCUPATIONS`・`ADDITIONAL_K_POINTS`・`SOLVENTS` などは生成されたカードの後に追加されます。プラグインが生成するカードと同名のものは置き換えられます。`bands` 計算で必要な `K_POINTS crystal_b` の経路をここに書くと、メッシュの代わりに使われます。
- **チェック**: 読み取れない行、`&IONS`・`&CELL` を持たない計算タイプへのそれらのキーワード、どのカードにも属さないテキスト、構造カードの置き換えは警告欄に表示されます。

-----

## 4. 擬ポテンシャルと ATOMIC_SPECIES

擬ポテンシャル（UPF ファイル）の指定を強力にサポートします：
- **ローカルフォルダのスキャン**: 手持ちの擬ポテンシャルフォルダ（SSSP や PseudoDojo など）を指定すると、構造中の元素に合致する UPF ファイル名を自動検出します。パターンに合うファイル、次に選んだ汎関数用のファイルを優先します。1 元素に複数のファイルがあるときは一覧から選べます（0.17.7）。
- **パターンマッチングのフォールバック**: 該当ファイルが見つからない場合、編集可能な命名パターン（例: `{El}.pbe-n-kjpaw_psl.1.0.0.UPF`）で自動補完します。
- **原子量**: IUPAC 標準原子量を自動入力します。

-----

## 5. K_POINTS の設定

- **自動 Monkhorst-Pack メッシュ**: グリッド分割数とシフト（`0` または `1`）の指定
- **逆空間分解能による設定**: 目標間隔（$\mathrm{\AA}^{-1}$）から必要な k 点分割数を自動計算。間隔は $2\pi$ を**含まない**値で指定します（$n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$）。VASP の `KSPACING` や pymatgen は $2\pi$ を含むため、それらの 0.2 はここでの約 0.032 に相当します。
- **Gamma 点のみ**: 分子や巨大セル向けに `K_POINTS gamma` を出力
- **スラブ対応**: 真空層が設定された軸の k 点を自動的に 1 に設定

-----

## 利用上の注意

追加 namelist／card のテキストは出力前に検証します。四面体法の占有には自動の一様 k 点メッシュが必要です。対角化法は `david`、`cg`、`paro`、`rmm-davidson`、`rmm-paro` から選べます。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。入力ファイルを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 6. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Quantum ESPRESSO Result Analyzer](./Plugin-Quantum-ESPRESSO-Result-Analyzer-JP) — `pw.x` およびポストプロセス出力の解析
- [プラグイン: VASP Input Generator](./Plugin-VASP-Input-Generator-JP) — VASP 入力生成
- [プラグイン: CP2K Input Generator](./Plugin-CP2K-Input-Generator-JP) — CP2K Quickstep 入力生成
- [プラグイン: Slab Builder](./Plugin-Slab-Builder-JP) — バルク結晶からのスラブ切り出し
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 結晶構造ビューア

-----

*このページは **Quantum ESPRESSO Input Generator v1.1.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
