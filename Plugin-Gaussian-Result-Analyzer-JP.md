# Plugin: Gaussian Result Analyzer（日本語）

**Gaussian Result Analyzer** は、Gaussian の出力（`.log`、`.out`）と formatted checkpoint（`.fchk`、`.fch`）を読み、軌道、基準振動、スペクトル、電荷、最適化経路を解析ウィンドウで表示します。MoleditPy のウィンドウの隣で動き、軌道・基準振動・スキャン点を選ぶと MoleditPy の 3D 表示が追従します。実際の Gaussian 16 の出力でテストし、軌道と電子密度は `cubegen` と照合しています。`.log` と `.out` はほかのプログラムと共通なので、まずヘッダーを確認し、ほかのプログラムの出力はそれを扱うプラグインに渡します。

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
| 追加の依存関係 | RDKit, PySide6, matplotlib, Pillow |

プラグインの一覧は [Official Plugins](./Official-Plugins-JP) を参照してください。廃止された Gaussian FCHK Loader、Gaussian Freq Analyzer、Gaussian MO Analyzer を置き換えます。

![Formaldehyde HOMO](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/mo.png)

-----

## 1. 解析

メインウィンドウによく使う解析のボタンがあり、出力にそのデータがあるときに有効になります。すべての項目は `Analysis` メニューにあります。複数ジョブのファイルでは、ウィンドウ上部に現れるドロップダウンで、ファイル全体か 1 つのジョブだけかを選べます。

一部のボタンは、Shift+クリックで別のウィンドウを開きます。Shift を押している間は、ボタンの表示がその名前に変わります。**MO Analysis** は電子密度 / ESP、**Forces** は収束のグラフ、**Atomic Charges** は結合の解析、**Dipole Moment** は Properties、**Thermochemistry** はエネルギー成分、**NMR** は EPR、**Select File** はフォルダーの選択です。

### 収束と構造

**SCF Trace** は、すべての SCF のエネルギーを反復回数に対してグラフにします。

**Optimization / Scan** は、各ステップ、またはスキャン座標に対するエネルギーをグラフにします。アニメーションの再生と GIF への保存ができます。2 つの座標のスキャンは 2D のエネルギーマップになります。3 つ以上の場合は、マップにする 2 つと、残りを固定する値を選びます。**Graph Settings...** で、タイトル、文字、色、等高線、エネルギーの上限を設定します。**Unselect** は、グラフを保存する前に選択中の点の印を消します。

**Forces** は、各構造の勾配を矢印で表示します。`Analysis ▸ Convergence Thresholds` は、最適化の収束条件を全ステップのグラフで表示します。

### 軌道と電子密度

**MO Analysis** は、エネルギー準位を HOMO/LUMO の印付きで一覧にし（番号は Gaussian と同じ）、軌道を等値面で表示します。制限・非制限の波動関数の、球面とデカルトの `s` から `i` までの殻に対応します。**Compare MOs** は最大 4 つの軌道を同時に表示します。色、等値、スタイル、グリッドはプリセットとして保存できます。

**Electron Density / ESP** は、電子密度、スピン密度、または電子密度の等値面に色付けした静電ポテンシャルを表示します。

- ポテンシャルは、既定では負の部分が赤です。**Fit to Surface** で色の範囲を面上の値に合わせます。
- 計算した結果は、**Regenerate** を押すまで再利用します。
- MP2、結合クラスター、TD-DFT の後の密度は、SCF 軌道のものです。

**Density of States** は、軌道エネルギーから状態密度を描きます。α と β は上下に分けます。

### 振動と熱化学

**Frequencies** は、すべての振動を Gaussian 自身のモード番号で一覧にし、アニメーションで表示します。スペクトルウィンドウで IR、Raman、VCD を表示します。1 つのジョブが振動数を複数回計算している場合は、**Frequency Set** で選びます。最初は最後の組を表示します。

**Thermochemistry** は、ZPE、エンタルピー、Gibbs エネルギー、エントロピー項を一覧にします。負の振動数はすべて虚振動として数えます。10 cm⁻¹ より小さいものには数値誤差の可能性があると表示するので、振動そのものを確認してください。

### スペクトルと磁気的性質

**TDDFT** は、励起状態を多重度付きで一覧にし、スペクトルを描きます。三重項を含む閉殻計算では、一重項だけを描きます。

**Vibronic Spectrum (FC / HT)** は、`Freq=FC`、`HT`、`FCHT` のスペクトルを、励起モード数ごとの成分と帰属したバンドとともに描きます。

**NMR** は、遮蔽定数と J 結合から計算したスペクトルを描きます。**Simulate Coupling** は多重線を一次で描き、**Second Order** はスピンハミルトニアンから計算してルーフ効果も再現します。**Auto Merge** は、対称性や速い回転で等価になる原子をまとめて統合し、そのまま保存します。ジアステレオトピックな水素や、アミドの 2 つのメチル基は統合しません。統合したピークの結合定数は 1 組になります。置換ベンゼンの水素の分裂を見るときは、統合を解いてください。結合したピークの組が 100 を超えると **Calculate** を押すまで計算しません。最新の結果は出力の隣に `<名前>-nmr_second_order.npz` として残り、次に開いたときに復元されます。ゴースト中心（Bq、NICS の計算点など）は、スペクトルと組成式から除きます。

**EPR** は、g テンソルと、等方的・異方的な超微細結合を一覧にします。

### 電荷、結合、エネルギー

**Atomic Charges** は、Mulliken、APT、CHELPG、Merz-Kollman、Hirshfeld、CM5、NPA の電荷を読みます。

**Dipole Moment** は、双極子をプログラムの出力どおりの向きの矢印で表示します。**Reverse vector** で反転し、**Anchor** で基準点を、**Position** で矢印の中点、根元、先端のどれをそこに置くかを選びます。励起状態の構造最適化では、**Density** で基底状態と切り替えられます。

**Bond Analysis** は、NBO の結果（自然軌道と二次摂動 E(2) 相互作用）を表示します。

**Energy Components** は、MP2、CCSD、CCSD(T) のエネルギーを表示します。

**Counterpoise Correction** は、補正後のエネルギーと BSSE を表示します。

**Solvation** は、PCM と SMD の設定と非静電エネルギーを表示します。

**Properties** は、回転定数、十六極子までの多極子モーメント、分極率、超分極率、旋光度を一覧にします。

### 周期系のジョブ

周期系（PBC）のジョブの並進ベクトルは、単位胞として読みます。**File ▸ Attach Unit Cell (PBC)** で単位胞を分子に保存すると、Large System Viewer で描画でき、MD 入力ジェネレーターでも使えます。3 次元未満の周期系には単位胞を付けません。

![Benzene IR-active mode with displacement vectors](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/main/img/frequencies.png)

-----

## 2. 出力ファイルと formatted checkpoint

`.log`/`.out` と `.fchk`/`.fch` は、同じ **Select File** ボタン、`File ▸ Select File`、ドロップで開けます。どちらかを開くと、同じ名前で同じジョブのもう一方が隣にあればそれも使うので、`Pop=Full` のないジョブでも `formchk job.chk job.fchk` で 3D の軌道を表示できます。checkpoint だけでも、構造、軌道、電荷、双極子、力、基準振動、励起状態、最適化ステップが得られます。

checkpoint に自然遷移軌道や自然軌道があり、出力に分子軌道がある場合は、MO ウィンドウのボタンで切り替えられます。どの励起状態の遷移軌道かは題名に表示されます。checkpoint に入るのは 1 つの状態の分だけなので（`Density=Transition=N`）、状態ごとに NTO の計算を分けてください。checkpoint には自然遷移軌道であることが書かれていないので、`.log`/`.out` を隣に置いてください。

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
moleditpy -r gaussian_result_analyzer parse job.log --job 2         # Link1 の 1 ステップ
```

`parse` は要約（バージョン、終了状態、組成式、電荷と多重度、SCF エネルギー、<S²>、HOMO/LUMO ギャップ、双極子、最適化、振動数、ギブズエネルギー、励起状態、NMR、電荷、NBO）を、`--json` ではウィンドウが読むデータを出力します。`xyz` は最終構造を、`--all` ではスキャン・IRC の各点または最適化の各サイクルを、コメント行にエネルギーを付けて書き出します。プラグインを含むフォルダーから `python -m gaussian_result_analyzer ...` としても同じです。

Link1 で複数のステップがあるファイルでは、値をファイル全体から読みます。ステップごとに最終エネルギーが異なるときは、要約の各値に `[job N]` を付けます。`--job N` で 1 ステップだけを表示します。

-----

## 4. 関連ページ

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md)、[Changelog](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer/blob/main/CHANGELOG.md)
- [Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP)、[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)、[GAMESS Result Analyzer](./Plugin-GAMESS-Result-Analyzer-JP)

-----

*このページは **Gaussian Result Analyzer v2.8.1** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
