# Plugin: ORCA Result Analyzer（日本語）

> [!WARNING]
> **v5.x 以前をお使いの方は v6.0.0 以降へ更新してください。** 以前のバージョンには、画面上ではもっともらしい見た目になり目視では気づけない不具合（Wrong results）がありました。特に MO キューブ生成の `f(±3)`・`g(±3, ±4)` 球面調和関数の符号誤り（分極基底を含む通常の有機分子でも軌道値が約 2〜3% ずれ、仮想軌道は大きく歪む）のほか、小さな虚振動の黙殺、複数ジョブの混在などが含まれます。**v6.0.1** へ更新し、旧版で作成した MO キューブ・図・エクスポートを確認・再生成してください。現在は実際の ORCA 5・6・7 出力に対する自動回帰テストを全機能に追加しています。
>
> **v6.2.0 以前をお使いの方は v6.2.1 へ更新してください。** 次の場合に、エラーなしで誤った値が表示されていました。(1) ORCA の「COMBINED ELECTRIC DIPOLE + MAGNETIC DIPOLE + ELECTRIC QUADRUPOLE」表を出力する計算の UV-Vis スペクトル（弱い振動子強度が 0.00000 に丸められる、または velocity 表現の値が length として表示される）、(2) サイクル上限に達した・未完了の構造最適化や、最後の SCF が収束しなかった計算での「Converged: Yes」、(3) 重原子の -1000 Eh 以下の内殻軌道で、軌道エネルギーと占有数が 0 と表示、(4) 1 つのジョブで NBO を複数回実行した場合に、電子数・Lewis・電子配置・NAO の表が最初の NBO 実行の値になる。該当する出力は v6.2.1 で開き直し、エクスポートを作り直してください。
>
> **v6.2.1 以前をお使いの方は v6.3.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 複数ジョブを含む出力、または同じファイル名で再計算した場合の軌道キューブ（別ジョブや古い計算の軌道が表示される）、`NEB-TS` 計算（エネルギー・振動数・軌道は遷移状態のものなのに構造は生成物が表示され、経路の表の列もずれる）、「(SCF not fully converged!)」などの注記が付いたエネルギー、`DoNTO true` または broken-symmetry 参照の TD-DFT。該当する出力は v6.3.0 で開き直し、図とエクスポートを作り直してください。
>
> **v6.3.0 以前をお使いの方は v6.4.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 開殻計算の NBO の表（片方のスピンの値が分子全体の値として表示され、ラジカルの不対電子の軌道が抜ける）、spin-flip TD-DFT（状態の多重度・エネルギー・強度）、CASSCF の多重度と収束の表示、2 つの座標を動かす緩和スキャン（構造の異なる点が重なる）。該当する出力は v6.4.0 で開き直し、図とエクスポートを作り直してください。
>
> **v6.4.0 以前をお使いの方は v6.4.1 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 出力に表がない遷移強度（ORCA 6 の EOM-CCSD の velocity 表現や CD スペクトルなど。0 と表示されていたものを「N/A」に変更）、3 つ以上の座標を動かす緩和スキャン（構造の異なる点が重なって表示される）。
>
> **v6.5.0 をお使いの方で、開殻フラグメントの EDA-NOCV を見た場合は v6.5.1 へ更新してください。** α と β のチャネルが 1 つの組として並び、合計が β だけの値になっていました。
>
> **v6.5.2 以前をお使いの方は v6.5.3 へ更新してください。** 未完了の構造最適化の軌道が最後の構造に描かれる、状態密度が出力にある最後の仮想軌道より上でゼロになる、多重極の表を出したジョブの SOC スペクトルが誤る、という問題を修正しました。

**ORCA Result Analyzer** は ORCA の出力ファイル（`.out`）を解析する総合ツールです。SCF 収束、分子軌道、構造最適化/スキャン軌跡、力、原子電荷、双極子モーメント、振動数、熱化学、TD-DFT、NMR、結合解析、post-HF エネルギーといった解析カテゴリごとに1つずつボタンを備えたハブウィンドウを持ち、各ボタンはモードレスウィンドウを開くので複数の結果を同時に見比べられます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_orca_result_analyzer_plugin`](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.out` ファイルオープナー（ドラッグ&ドロップまたは `File ▸ Import`）+ `Extensions ▸ ORCA Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6, matplotlib, Pillow, scipy；`nmrsim` はオプション（NMR ツールの J カップリング多重線シミュレーション用） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要

ORCA の `.out` ファイルを MoleditPy にドロップする（または Extensions メニューから開いて **Select File** を使う）と、ハブウィンドウにカテゴリボタンの列が表示されます：**SCF Trace**、**MO Analysis**、**Optimization / Scan**、**Forces**、**Atomic Charges**、**Dipole Moment**、**Frequencies**、**Thermochemistry**、**TDDFT**、**NMR**、さらにそれぞれのセクションから到達できる **Bond Analysis** と post-HF のエネルギー/プロパティパネル。すべてのウィンドウはモードレスなので、IR スペクトルと最適化軌跡を並べて開いておくことができます。

共通の便利機能：`.out` ファイルまたはフォルダ全体のドラッグ&ドロップ（フォルダの場合は「Select from Directory」ピッカーが表示されます）、キーボードショートカット Ctrl+O（Open File）、Shift+Ctrl+O（Select Directory）、Ctrl+R（Reload）、Ctrl+W（Close Window）、テーブルの Ctrl+C コピー対応、プリセット・NMR 参照標準・保存済みピークマージはすべてセッションをまたいで保持されます。大きな `.out` を読み込む間は進捗ダイアログ（Cancel ボタン付き）がパース状況を表示し、メインウィンドウのタイトルは実際に開いているファイル名に更新されます。

-----

## 2. 解析ウィンドウ

### SCF Trace

出力ファイル全体にわたる SCF サイクルエネルギーを1本につなげたプロット。Matplotlib のズーム/パン/保存に完全対応。

### MO Analysis

HOMO/LUMO タグ付きの軌道エネルギー/占有数テーブル。3D の cube 等値面（スムーズシェーディング、不透明度調整可能）を生成し、可視化プリセット（色、等値、スタイル。6.2.0 からは Grid Resolution・Calc Boundary Margin も含む）の保存/管理ができます。cube 生成に必要なキーワード（例：`Print[P_Basis] 2`）が `.out` に無い場合は警告します。球面 `s`〜`i`（`L=0..6`）シェルに対応し（6.0.0）、ORCA の `m=±3, ±4, ±5, ±6` 符号規約を `orca_plot` の cube 出力と照合済みです。6.2.0 からは、複数軌道のキューブ生成が基底評価共有＋並列処理と書き出し最適化により約 3〜3.5 倍高速化（出力は完全一致）されました。

**Compare MOs**（MO テーブルの右クリックメニューまたは行選択から到達）は最大4軌道を同時に表示し、それぞれ独自のローブカラー、等値、不透明度、スタイルを持ちます。デフォルトは HOMO/LUMO/LUMO+1/HOMO-1、不足している cube はオンデマンドで生成、**Sync Iso** ボタンですべてのスロットを最初のスロットの等値レベルに合わせられます。

### Electron Density / ESP

`Analysis ▸ Electron Density / ESP`（6.5.0）では、電子密度、スピン密度、電子密度の等値面に色付けした静電ポテンシャル（ESP）を表示します。等値、色、不透明度、グリッドは、それぞれ別に設定できます。計算結果は保存され、**Regenerate** を押すまで再利用されます（6.5.4。ESP は等値面の値ごとに保存）。使われたグリッドもウィンドウに表示されます。ESP のカラーマップは Mapped Cube Viewer と同じで（既定は `jet_r`、負が赤）、色の範囲は変更でき、**Fit to Surface** で面上の値に合わせられます。面上の最小値と最大値は a.u. と kcal/mol で表示します。いずれも出力に書かれた軌道から計算するので、MO のキューブと同じキーワードが必要です。MP2 や結合クラスターの後は、参照軌道のものになります。計算済みのキューブと ESP は再利用します。結果は ORCA 自身のキューブファイルと `orca_vpot` に一致します（[6.5.0 のリリースノート](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin/releases/tag/v6.5.0) を参照）。

### Analysis メニューのその他の項目（6.5.0）

- **Density of States**: 軌道エネルギーからの全状態密度。α と β は上下に分けて描きます。
- **EPR / Mössbauer**: g 行列、ゼロ磁場分裂、超微細結合、電場勾配、四極子分裂、核位置の電子密度、交換相互作用 J。
- **Spin-Orbit Coupling / NTO**: 一重項と三重項の間の行列要素と、自然遷移軌道。スピン軌道補正後のスペクトルは、TDDFT ウィンドウの `States` で選べます。
- **Vibronic Spectrum (ESD)**: 吸収、蛍光、りん光のスペクトルと、その Franck-Condon / Herzberg-Teller 成分、速度定数。曲線は出力の隣にある ORCA の `.spectrum` ファイルから読みます。
- **Solvation**: CPCM、SMD、MOIST のエネルギー項と設定、ORCA 7 の GSOLV のまとめ。
- **Interaction Energy (EDA / LED)**: EDA-NOCV の各項とチャネル、局所エネルギー分割。
- **Conformers (GOAT)**: エネルギーとボルツマン分布。`.finalensemble.xyz` が出力の隣にあれば、選んだ配座を 3D に表示します。

VCD スペクトルは **Frequencies** のスペクトルウィンドウに、回転定数、四極子モーメント、分極率、計算時間は **Properties** にあります。

### Optimization / Scan

ステップごとのエネルギープロットをインタラクティブに表示 — 点をクリックするとそのステップの3D構造を読み込みます。絶対/相対エネルギーの切り替え（kJ/mol, kcal/mol, eV, Eh）、対数スケールオプション、調整可能な FPS での Play/Pause 軌跡アニメーション。プロットは画像として、軌跡アニメーション全体は GIF としてエクスポートできます。 2 つの座標を動かすスキャンは 2D エネルギーマップで表示されます。3 つ以上の座標の場合（6.4.1）は、選んだ 2 つをマップにし、残りは選択した値に固定します。**Graph Settings...** に、絶対/相対エネルギー・単位・対数表示・X 軸のほか、タイトル、軸ラベル、文字サイズ、色、等高線の数、線上の数値、軸の入れ替え、エネルギー上限をまとめました。変更はすぐ反映され、グラフの設定は次回も使われます。**Unselect** で、選択中の点の印を消してからグラフを保存できます。

### Forces

最適化/スキャンの各ステップの力ベクトルを、ベクトル長の Auto Scale、ステップ移動（前後ボタン + スライダー）、収束状況の読み取り（RMS/MAX Gradient、RMS/MAX Step）とともに表示し、緑（収束）/赤（未収束）で色分けします。Forces ボタンを Shift+クリックすると、指標ごとに色を合わせた Y 軸と指標ドロップダウンを持つモードレスの **Threshold Graph** が開きます。全データテーブルにはすべての勾配/力の成分と大きさが表示されます。

### Atomic Charges

Mulliken、Löwdin、Hirshfeld、Mayer、CHELPG、MBIS、RESP、NBO のうち、ファイルにある電荷・population のテーブル。選択した電荷/population の種類に応じて3D原子を色分けします。

### Dipole Moment

全双極子モーメントの大きさと方向を3Dベクトルで可視化します。矢印の向きは ORCA の出力どおりで、**Reverse vector** で反転できます（以前のバージョンで保存した反転設定は引き継ぎます）。**Anchor** で基準点を幾何重心・質量中心・核電荷中心・座標原点から選び、**Position** で矢印の中点（デフォルト）・根元・先端のどれをそこに置くかを選びます。軸の太さ **Width** は Å 単位で一定なので、大きな双極子でも太い矢印が構造を隠しません。

### Frequencies

対話的なピークラベル付きの IR/Raman スティックおよびガウス幅広げスペクトルに加え、3D構造上にベクトル矢印として表示されるアニメーション基準振動モード。3D Vector Appearance ボックスは2つのタブに分かれています：変位ベクトルを表示する **Mode Vectors** と、各 IR 活性モードの遷移双極子微分（そのモードを歩んだときに双極子がどちら向きに動くか）を表示する **Dipole Change** です。後者は分子の重心から一度だけ描画され（弱いモードでも見えるよう長さは大きさの平方根に比例します）、表示/スケール/解像度/色/透過度をモードベクトルとは独立に設定できます。

モード一覧で隠すのは、ORCA がちょうど 0.00 と出力する先頭のモード（射影された並進・回転）だけで、小さな虚振動を含めすべての振動を表示します（5.5.1。それ以前は先頭の 6 本または 5 本が ±20 cm⁻¹ 以内だと隠していたため、直線分子の最も低い振動が隠れることがありました）。 1つのジョブが振動数を複数回計算している場合（`Calc_Hess` / `Recalc_Hess` 付きの `OptTS` や、最適化のあとの `Freq`）、**Frequency Set**（6.3.0）でどの組をモード一覧・スペクトル・3D 矢印に表示するか選べます。最初は最後の組を表示します。

### Thermochemistry

Electronic Energy / ZPE / Enthalpy / Gibbs のサマリーで、振動/回転/並進成分の内訳もオプションで表示できます。

**虚振動**（5.5.0）：負の振動数はすべて虚振動として数え、ORCA 自身の `***imaginary mode***` の表示と一致させます（射影された並進・回転は 0.00 と出力されるので数えません）。値は表・ステータス表示・CLI の要約に一覧します。10 cm⁻¹ より小さいものも数えたうえで、数値誤差の可能性がある旨（モードを確認するよう）を添えます。3.11.0〜5.4.1 はこれを黙って除いていたため、小さな虚振動のある構造が極小と表示されていました。これらの版で読んだ極小構造は確認し直してください。

5.3.0 からは、表が **Property**・**Value**・**Unit** の列に分かれ、値を表計算ソフトに数値として貼り付けられます。**Ctrl+C** または右クリックの **Copy Selection** で、選んだセルだけをタブ区切りでコピーします。**Copy All**、またはセルを 1 つ以下しか選んでいないときの **Copy to Clipboard** は、見出し付きで表全体をコピーします。**Energy unit**（Eh、kcal/mol、kJ/mol、eV。CODATA 2018 の換算係数）で、詳細な補正項とエントロピー項を含むすべてのエネルギー行を換算します。温度は K のままです。コピーと CSV 出力は表示中の単位に従い、選んだ単位は他の熱化学の設定と一緒に保存されます。

### TDDFT

調整可能なσでのガウス幅広げによる吸収・CD スペクトルと、ピークスティック重ね合わせのトグル。

5.4.0 から、三重項を含む TD-DFT/TDA 計算ではすべての状態を多重度付きで読み取ります。4.0.2〜5.3.3 では三重項が落ちていました。閉殻計算の三重項には振動子強度がないため、スペクトルウィンドウは引き続き基底状態と同じ多重度だけを描き、コマンドラインの要約は多重度ごとの状態数を示します。

### NMR

TMS、CDCl₃、DMSO-d6 などの実験参照標準に対してプロットされる核種別（1H/13C/…）スティックスペクトルで、J カップリング/一次多重度を用いた多重線シミュレーションと調整可能なローレンツ線幅を備えます。**Custom References** ダイアログで独自の δ_ref/σ_ref 標準を追加・管理できます。等価な原子は手動でマージでき、明示的な **Save Merges** ボタンがあります（未保存のマージがある状態で閉じようとすると確認プロンプトが表示されます）。スペクトルのピークと3D原子は双方向に同期しており、一方を選択すると他方がハイライトされます。オプションの「Show shift values」3Dラベルモードでは、マージされた原子について `δ original → merged` が表示されます。

5.4.0 から、ゴースト原子（`H:`、主に NICS のプローブ点）を水素として数えなくなりました。組成式と原子数から除き（以前は、ゴースト 18 個を含む C22H12O4 を C22H30O4 と表示していました）、NMR ウィンドウには実在の核だけを並べ、読み取ったデータには各ゴースト点を NICS 値（−σ）付きで載せます。

### NICS（オプション）

`Analysis ▸ NICS Analysis...` は、アナライザーで既に開いている出力ファイルを別プラグインの [ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) にそのまま渡すため、ファイル選択をやり直す必要がありません。このメニュー項目は、そのプラグインがインストールされ読み込まれている場合にのみ表示されます（Analysis メニューを開くたびに再確認されるため、セッション中にインストールしても反映されます）。インストールされていない場合は非表示のままです。

### Bond Analysis

Mayer 結合次数行列テーブルと、%s/%p/%d/%f 混成の内訳を持つ NBO 軌道リスト（行をダブルクリックすると生の NBO 詳細を表示）、さらに E(2) 二次摂動ドナー–アクセプターテーブル。行を選択すると関与する原子が3Dでハイライトされます。

5.1.0 からは、Lewis / 非 Lewis 占有数の集計も表示し、NBO 出力の残りの部分を 4 つのタブで読めます。**NBO Population**（原子ごとの Core / Valence / Rydberg）、**NBO Configurations**（自然電子配置。殻は 1s/2s/2p の順）、**NAO**（自然原子軌道の占有数とエネルギー）、**Bond Bending**（混成軌道の方向性と結合の曲がり）です。各タブは出力にその節があるときだけ表示されます。扱う NBO データは Gaussian Result Analyzer と同じになりました。

5.1.1 からは、100 原子を超える分子でも NBO の表を最後の行まで読みます。NBO は原子番号 100 以降を元素記号に詰めて印字する（`H100`、`Cl101`）ため、以前の版ではそれらの原子が NBO 電荷や各表から抜け、拡張した表も 54 原子・78 原子で打ち切られていました。

### Post-HF Energies & Properties

参照/相関（MP2, CCSD）/三重励起（CCSD(T)）のエネルギー成分内訳、スピン汚染 ⟨S²⟩、分散補正プロパティのための独立したパネル。

-----

## 3. 典型的なワークフロー

1. ORCA 計算を実行し、`.out` ファイルを取得する。
2. それを MoleditPy にドラッグする（または `Extensions ▸ ORCA Result Analyzer` を開いて **Select File**）。
3. まず **SCF Trace** を開いて計算が実際に収束したことを確認する。
4. Opt または Scan ジョブの場合、**Optimization / Scan** を開いてエネルギープロファイルを確認し、軌跡をステップごとに確認する。
5. **MO Analysis** を開いて HOMO/LUMO の cube を可視化するか、**Compare MOs** で複数の軌道を並べて見る。
6. **Frequencies** で IR スペクトルと基準振動モードのアニメーションを、**Thermochemistry** で ΔH/ΔG を確認する。
7. 励起状態ジョブの場合は **TDDFT** を、NMR ジョブの場合は **NMR** を開いて等価原子をマージし、**Save Merges** する。
8. 計算が出力するプロパティに応じて **Atomic Charges**、**Dipole Moment**、**Bond Analysis**、または **Post-HF** パネルを使用する。

-----

## コマンドライン

5.2.0 からは、MoleditPy 5.3.0 以降で、ウィンドウを開かずに出力を読めます。

```
moleditpy -r orca_result_analyzer parse job.out                 # 要約
moleditpy -r orca_result_analyzer parse job.out --json          # 読み取ったデータ全部を JSON で
moleditpy -r orca_result_analyzer parse job.out --json -s scf_energy -s thermal -o job.json
moleditpy -r orca_result_analyzer xyz job.out                   # 最終構造（5.2.1）
moleditpy -r orca_result_analyzer xyz job.out --all -o traj.xyz # 全ステップ（5.2.1）
moleditpy -r orca_result_analyzer parse job.out --job 1         # 複数ジョブのファイルの前のジョブ（5.4.0）
```

要約には、ORCA のバージョン、終了状態、組成式、SCF エネルギー、<S²>、HOMO/LUMO ギャップ、双極子、最適化のステップ数と収束したかどうか、振動数（虚振動の数とすべての値）、Gibbs エネルギー、励起状態、NMR、電荷、NBO を出し、最後にデータの項目名を並べます。`--json` は解析ウィンドウが使うのと同じデータを出力し、`--section`（`-s`、複数指定可）で項目を絞り、`-o` でファイルに書きます。読めないファイルや、何も読み取れなかったファイルは終了コード 1 で終わります。`xyz`（5.2.1）は最終構造を Å 単位の XYZ で書き、コメント行にエネルギーを入れます。`--all` を付けると、スキャンや IRC の各点を、点がなければ最適化の各サイクルを、複数フレームの XYZ で書きます。ウィンドウを作らないので、画面のないサーバーでも動きます。

`-r` は `--run-plugin` の短縮形で、`moleditpy --list-plugins` でこの方法で実行できるプラグインの一覧を表示できます。`python -m orca_result_analyzer parse job.out` でも動きます。MoleditPy をインストールした Python で、`orca_result_analyzer` フォルダーを含むフォルダー（プラグインフォルダー、またはリポジトリのチェックアウト）から実行してください。MoleditPy のランチャーは不要です。

-----

## 利用上の注意

特性、軌道基底、軌跡、Cube の検索は出力内の対応する計算を使用します。

**複数ジョブの出力**（`$new_job`、compound ジョブ）：5.4.0 から各ジョブを別々に読み取り、ウィンドウの **ジョブ選択** で切り替えられます。解析ウィンドウと最上位のデータは最後のジョブを表します。ORCA 6 はジョブを `$$$ JOB NUMBER n $$$` の見出しで区切りますが、4.1.3〜5.3.3 はこれを認識せず、異なるジョブの値が混ざることがありました（あるジョブの SCF エネルギーと別のジョブの Gibbs エネルギーが並ぶなど）。コマンドラインの要約は値に `[job N]` を付けてジョブを一覧し、`--job N` で前のジョブを表示します。取得できないサイクルのエネルギーは欠測として表示します。スペクトル CSV は表示中のスティック値と単位を含めます。NMR の結合シミュレーションは既定でオフで、キャンセルに対応します。カスタム参照値を変更するとシフトを再計算します。

-----

数値検証の範囲と残る制約は [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) を参照してください。

-----

## 4. See also

- [Official Plugins](./Official-Plugins-JP) — プラグイン全カタログ
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — この `.out` ファイルの元になった `.inp` の生成
- [ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) — `Analysis ▸ NICS Analysis...` から呼び出されるオプションのプラグイン
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)

-----

*このページは **ORCA Result Analyzer v6.5.5** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
