# Plugin: Gaussian Result Analyzer（日本語）

> [!WARNING]
> **v1.x 以前をお使いの方は v2.0.0 へ更新してください。** 以前のバージョンには、画面上ではもっともらしい見た目になり目視では気づけない不具合（Wrong results）がありました。`f`/`g` 軌道の符号やデカルト規格化・順序の誤り、小さな虚振動の黙殺、開殻 NBO や複数ステップ振動数計算の座標取り違えなどが含まれます。**v2.0.0** へ更新し、旧版で作成した MO キューブ・図・エクスポートを確認・再生成してください。現在は実際の Gaussian 16 出力に対する自動回帰テストを全機能に追加しています。
>
> **v2.2.0 以前をお使いの方は v2.3.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 同じファイル名で再計算した後の軌道キューブ（古い軌道が表示される）、MP2・CCSD・二重混成汎関数・TD-DFT の構造最適化・スキャン・IRC のエネルギー（SCF エネルギーが表示される）、`Geom=AllCheck` を使った 50 原子超の計算や実行中の最適化での勾配の矢印、指数表記で出力される半経験的手法のエネルギー、同じファイルで別のジョブが続くスキャン、最後の最適化が未完了でも「Optimization converged: Yes」になる場合。該当する出力は v2.3.0 で開き直し、図とエクスポートを作り直してください。
>
> **v2.3.0 以前をお使いの方は v2.4.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: ONIOM 計算（1 つの層だけのエネルギー・双極子・軌道・電荷が表示される）、原子を固定した計算の振動（変位が別の原子に描かれる）、MP3・MP4・QCISD(T)・BD(T) の各ステップのエネルギー、構造最適化・スキャン・EOM-CCSD の checkpoint ファイル、開殻計算の NBO 7 の表、2 つの座標を動かすスキャン。該当する出力は v2.4.0 で開き直し、図とエクスポートを作り直してください。
>
> **v2.5.1 以前をお使いの方は v2.5.2 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: `TDA`・`CIS` による励起状態の構造最適化の各ステップのエネルギー（基底状態の値が表示される）、1 つのファイルに Forward と Reverse の IRC がある場合、checkpoint に保存した自然軌道（占有数がエネルギーとして表示される）、アスタリスクで出力された軌道エネルギー、Hartree-Fock の後に続く CASSCF の電子密度と静電ポテンシャル、`SCF=XQC` を使った rigid scan、実行中の構造最適化、同じフォルダーに同名の `.log` と `.out` がある場合の軌道キューブ。
>
> **v2.5.2 以前で、自然遷移軌道（`Pop=(NTO,SaveNTO)`）を保存した checkpoint をお使いの方は v2.5.3 へ更新してください。** 重みが軌道エネルギーとして表示され、隣にある出力の分子軌道とも置き換わっていたため、TD-DFT ウィンドウの `8 -> 9` などの番号が別の軌道を指していました。
>
> **v2.4.0 以前をお使いの方は v2.4.1 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 複数ジョブのファイル（中性分子の軌道とカチオンの電荷のように、別のジョブの値が並ぶことがある）、3 つ以上の座標を動かすスキャン（構造の異なる点が重なって表示される）、実行中の MP2・結合クラスター・ダブルハイブリッド・TD-DFT の最適化や rigid スキャン（最後の点が SCF エネルギーになることがある）。該当するファイルは v2.4.1 で開き直し、画像や書き出しを作り直してください。

**Gaussian Result Analyzer** は、Gaussian の出力（`.log`、`.out`）と formatted checkpoint（`.fchk`、`.fch`）を読み、軌道、基準振動、スペクトル、電荷、最適化経路を解析ウィンドウで表示します。MoleditPy のウィンドウの隣で動き、軌道・基準振動・スキャン点を選ぶと MoleditPy の 3D 表示が追従します。パーサーと軌道エンジンは実際の Gaussian 16 の出力で確認しています。

Gaussian は Gaussian, Inc. の登録商標です。このプラグインは独立したプロジェクトで、Gaussian, Inc. との提携や承認はありません。読み込むファイルを作るには、ライセンスを受けた Gaussian が必要です。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gaussian_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.log` / `.out` / `.fchk` / `.fch` のオープナー + `Extensions ▸ Gaussian Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6, matplotlib, Pillow。任意で `nmrsim` |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。廃止された Gaussian FCHK Loader、Gaussian Freq Analyzer、Gaussian MO Analyzer を置き換えます。

![Formaldehyde HOMO](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/mo.png)

-----

## 1. 解析

メインウィンドウには解析ごとのボタンがあり、出力にそのデータがあるときに有効になります。複数ジョブのファイルでは、**ジョブ選択**（2.4.1）でファイル全体か 1 つのジョブだけかを選べます。

- **SCF の推移**：ジョブ中のすべての SCF について、反復回数に対するエネルギー。
- **分子軌道**：HOMO/LUMO を示したエネルギー準位（2.0.0 から Gaussian と同じ 1 始まり番号）と、制限・非制限波動関数の 3D 等値面。純粋（球面）・デカルトの `s`〜`i` 殻（`5D`/`6D`、`7F`/`10F`、`9G`/`15G`、`11H`/`21H`、`13I`/`28I`、`.fchk`・`.log` 両対応）に対応します。**Compare MOs** で最大 4 つの軌道を並べられます。2.2.0 からは、複数軌道のキューブ生成が基底評価共有＋並列処理と書き出し最適化により約 3〜3.5 倍高速化（出力は完全一致）され、MO プリセットに Grid Resolution と Calc Boundary Margin も保存・復元されます。
- **最適化とスキャン**：ステップに対するエネルギー、緩和スキャンではスキャン座標に対するエネルギー。アニメーションと GIF 書き出し付き。 2 つの座標を動かすスキャンは 2D エネルギーマップで表示されます。3 つ以上の座標の場合（2.4.1）は、選んだ 2 つをマップにし、残りは選択した値に固定します。**Graph Settings...** に、絶対/相対エネルギー・単位・対数表示・X 軸のほか、タイトル、軸ラベル、文字サイズ、色、等高線の数、線上の数値、軸の入れ替え、エネルギー上限をまとめました。変更はすぐ反映され、グラフの設定は次回も使われます。**Unselect** で、選択中の点の印を消してからグラフを保存できます。
- **力**：各構造の勾配を、表示している向きに回転して示します。
- **原子電荷**：Mulliken、APT、CHELPG、Merz-Kollman、Hirshfeld、CM5、NPA。
- **双極子モーメント**：構造上のベクトルとして表示。向きはプログラムの出力どおりで、**Reverse vector** で反転できます（以前のバージョンで保存した反転設定は引き継ぎます）。**Anchor** で基準点を幾何重心・質量中心・核電荷中心・座標原点から選び、**Position** で矢印の中点（デフォルト）・根元・先端のどれをそこに置くかを選びます。軸の太さ **Width** は Å 単位で一定なので、大きな双極子でも太い矢印が構造を隠しません。
- **振動数**：IR と Raman 強度付きの基準振動をアニメーション表示。小さな虚振動を含め、すべての振動を一覧に表示します（1.7.1。それ以前は先頭の 6 本または 5 本が ±20 cm⁻¹ 以内だと隠していたため、柔らかい分子の低い振動が隠れることがありました）。Mode 列には、ログと同じ 1 から数えた Gaussian 自身のモード番号を表示します（1.7.2。それ以前は 0 から数えていました）。 1つのジョブが振動数を複数回計算している場合（`Opt=CalcFC`、`CalcAll`、`RecalcFC=N` のあとの `Freq`）、**Frequency Set**（2.3.0）でどの組をモード一覧・スペクトル・3D 矢印に表示するか選べます。最初は最後の組を表示します。
- **熱化学**：ZPE、エンタルピー、ギブズエネルギー、エントロピー項。**虚振動**（1.7.0）：負の振動数はすべて虚振動として数え、Gaussian は振動モードだけを出力するのでそのまま数えます。値は表・ステータス表示・CLI の要約に一覧します。10 cm⁻¹ より小さいものも数えたうえで、数値誤差の可能性がある旨（モードを確認するよう）を添えます。0.1.1〜1.6.1 はこれを黙って除いていたため、小さな虚振動のある構造が極小と表示されていました。これらの版で読んだ極小構造は確認し直してください。
- **TD-DFT**：励起状態とシミュレートしたスペクトル。1.6.0 から、各状態にラベル（`Singlet-A`、`Triplet-B2`）から読んだ多重度を付けます。三重項を含む閉殻計算では、スペクトルウィンドウに一重項だけを表示します。
- **NMR**：遮蔽定数と J 結合、シミュレートしたスペクトル。1.6.0 から、ゴースト中心（Bq、NICS の点など）を区別します。ウィンドウには実在の核だけを表示し、組成式から除き、読み取ったデータには各ゴースト点を NICS 値（−σ）付きで載せます。
- **NBO**：自然軌道と二次摂動 E(2) 相互作用。
- **post-HF エネルギー**：MP2、CCSD、CCSD(T) の補正と D3 分散。
- **Electron Density / ESP**（2.5.0、`Analysis` メニュー）: 電子密度、スピン密度、電子密度の等値面に色付けした静電ポテンシャル（ESP）を表示します。等値、色、不透明度、グリッドは、それぞれ別に設定できます。計算結果は保存され、**Regenerate** を押すまで再利用されます（2.5.5。ESP は等値面の値ごとに保存）。使われたグリッドもウィンドウに表示されます。ESP のカラーマップは Mapped Cube Viewer と同じで（既定は `jet_r`、負が赤）、色の範囲は変更でき、**Fit to Surface** で面上の値に合わせられます。占有軌道から計算し（キーワードは 3D 軌道と同じ。checkpoint でも可）、MP2、結合クラスター、TD-DFT の後は SCF 軌道のものになります。結果は `cubegen`（全格子点で比較） に一致します（[リリースノート](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/releases/tag/v2.5.0)を参照）。
- **Density of States**（2.5.0）: 軌道エネルギーからの全状態密度。α と β は上下に分けて描きます。
- **Vibronic Spectrum (FC / HT)**（2.5.0）: `Freq=FC`、`HT`、`FCHT` のスペクトルを nm、eV、cm⁻¹ で表示し、励起モード数ごとの成分と帰属したバンドも示します。**VCD** スペクトル（`Freq=VCD`）は Frequencies のスペクトルウィンドウにあります。
- **EPR**（2.5.0）: g テンソル、等方的 Fermi 接触結合、異方的スピン双極子結合。
- **Solvation**、**Counterpoise Correction**（2.5.0）: PCM と SMD の設定と非静電エネルギー、補正後のエネルギーと BSSE。
- **Properties**（2.5.0）に、回転定数、四極子から十六極子までのモーメント、静的・動的分極率と超分極率、旋光度を追加しました。

**周期系（PBC）ジョブ**：orientation の表にある並進ベクトルと、formatted checkpoint の "Translation vectors" を、3つのダミー原子ではなく単位胞として読みます。**File ▸ Attach Unit Cell (PBC)** で単位胞を読み込んだ分子に `moleditpy_cell` として保存するので、Large System Viewer で単位胞を描画でき、MD 入力ジェネレーターでも使えます。3次元未満の周期系は原子を残し、単位胞は付けません。

`.log` と `.out` はほかのプログラムと共通の拡張子なので、まずヘッダーを確認し、ほかのプログラムの出力はそれを扱うプラグインに渡します。

![Benzene IR-active mode with displacement vectors](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/frequencies.png)

-----

## 2. 出力ファイルと formatted checkpoint

`.log`/`.out` と `.fchk`/`.fch` は、同じ **Open** ボタン、File ▸ Open、ドロップで開けます。どちらかを開くと、同じ名前で同じジョブのもう一方が隣にあればそれも使うので、`Pop=Full` のないジョブでも `formchk job.chk job.fchk` で 3D の軌道を表示できます。checkpoint だけでも、構造、軌道、電荷、双極子、力、基準振動、励起状態、最適化ステップが得られます。

checkpoint に自然遷移軌道や自然軌道があり、出力に分子軌道がある場合は、MO ウィンドウのボタンで切り替えられます（2.5.3）。どの励起状態の遷移軌道かは題名に表示されます（2.5.4）。checkpoint に入るのは 1 つの状態の分だけなので（`Density=Transition=N`）、状態ごとに NTO の計算を分けてください。checkpoint には自然遷移軌道であることが書かれていないので、`.log`/`.out` を隣に置いてください。

一部の解析で route セクションに必要なキーワード：

| 解析 | route キーワード |
| :--- | :--- |
| 3D の軌道 | `Pop=Full GFInput IOp(6/7=3)` |
| CHELPG・Merz-Kollman 電荷 | `Pop=CHELPG` または `Pop=MK` |
| Hirshfeld・CM5 電荷 | `Pop=Hirshfeld` |
| NBO | `Pop=NBO` |
| Raman | `Freq=Raman` |
| 力 | `Force`、または `#P` 付きの `Opt` |
| J 結合 | `NMR=(GIAO,SpinSpin)` |
| SCF の推移 | `#P` |

MO ウィンドウには、軌道用のキーワードをクリップボードにコピーするボタンがあります。

-----

## 3. コマンドライン

ウィンドウなしでも動くので、スクリプト、バッチジョブ、リモートシェルから使えます（MoleditPy 5.3.0 以降）。

```bash
moleditpy -r gaussian_result_analyzer parse job.log                 # 要約
moleditpy -r gaussian_result_analyzer parse job.log --json -s thermal -s frequencies
moleditpy -r gaussian_result_analyzer xyz job.log -o final.xyz      # 最終構造
moleditpy -r gaussian_result_analyzer xyz job.log --all -o path.xyz # 全ステップ
moleditpy -r gaussian_result_analyzer parse job.log --job 2         # Link1 の 1 ステップ（1.6.0）
```

`parse` は要約（バージョン、終了状態、組成式、電荷と多重度、SCF エネルギー、<S²>、HOMO/LUMO ギャップ、双極子、最適化、振動数、ギブズエネルギー、励起状態、NMR、電荷、NBO）を、`--json` ではウィンドウが読むデータを出力します。`xyz` は最終構造を、`--all` ではスキャン・IRC の各点または最適化の各サイクルを、コメント行にエネルギーを付けて書き出します。プラグインを含むフォルダーから `python -m gaussian_result_analyzer ...` としても同じです。

**Link1 のジョブステップ**（1.6.0）：読み取ったデータに各ステップ（ルート、SCF エネルギー、<S²>、最適化、熱化学、件数）を並べます。最上位の値はこれまでどおりファイル全体から読みます。ステップごとに最終エネルギーが異なるときは、要約の各値に `[job N]` を付けてステップを一覧し、`--job N` で 1 ステップだけを表示します。

-----

## 利用上の注意

球面・デカルトの `s`〜`i` 軌道（Gaussian `cubegen` 出力との照合）を含め、すべての機能はリポジトリの自動テストにある実際の Gaussian 16 のジョブで確認しています。

-----

## 4. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP)、[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)、[GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)

-----

*このページは **Gaussian Result Analyzer v2.5.5** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
