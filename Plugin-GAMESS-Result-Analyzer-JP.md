# Plugin: GAMESS Result Analyzer（日本語）

**GAMESS Result Analyzer** は、GAMESS (US) の出力（`.log`、`.out`）を読み、軌道、基準振動、スペクトル、電荷、最適化経路を解析ウィンドウで表示します。MoleditPy のウィンドウの隣で動き、軌道・基準振動・最適化ステップを選ぶと MoleditPy の 3D 表示が追従します。GAMESS 2024 R2 の実際の出力でテストし、電子密度は GAMESS 自身が書くグリッドと照合しています。`.log` と `.out` はほかのプログラムと共通なので、まずヘッダーを確認し、ほかのプログラムの出力はそれを扱うプラグインに渡します。

このプラグインは独立したプロジェクトで、アイオワ州立大学の Gordon グループとの提携や承認はありません。読み込むファイルを作るには GAMESS が必要です。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_gamess_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.log` / `.out` のオープナー + `Extensions ▸ GAMESS Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6, matplotlib, Pillow |

プラグインの一覧は [Official Plugins](./Official-Plugins-JP) を参照してください。

![MoleditPy with the GAMESS Result Analyzer open on a benzene optimization and Hessian](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gamess_result_analyzer/main/img/main.png)

-----

## 1. 解析

メインウィンドウによく使う解析のボタンがあり、出力にそのデータがあるときに有効になります。すべての項目は `Analysis` メニューにあります。

一部のボタンは、Shift+クリックで別のウィンドウを開きます。Shift を押している間は、ボタンの表示がその名前に変わります。**MO Analysis** は電子密度 / ESP、**Forces** は収束のグラフ、**Atomic Charges** は結合の解析、**Dipole Moment** は Properties、**Thermochemistry** はエネルギー成分、**Select File** はフォルダーの選択です。

### 収束と構造

**SCF Trace** は、すべての SCF のエネルギーを反復回数に対してグラフにします。

**Optimization** は、各ステップに対するエネルギーをグラフにします。アニメーションの再生と GIF への保存ができます。**Graph Settings...** で、タイトル、文字、色、等高線、エネルギーの上限を設定します。**Unselect** は、グラフを保存する前に選択中の点の印を消します。GAMESS にはスキャンのキーワードがないため、緩和スキャンの表示はありません。

**Forces** は、各構造の勾配を矢印で表示します。`Analysis ▸ Convergence Thresholds` は、最適化の収束条件を全ステップのグラフで表示します。

### 軌道と電子密度

**MO Analysis** は、エネルギー準位を HOMO/LUMO の印付きで一覧にし、軌道を等値面で表示します。制限・非制限の波動関数の、デカルトの `s` から `i` までの殻に対応します。**Compare MOs** は最大 4 つの軌道を同時に表示します。色、等値、スタイル、グリッドはプリセットとして保存できます。最適化の後、GAMESS は最終構造で占有軌道と一部の仮想軌道だけを再出力します。すべてを見るには `NPRINT=7` で一点計算をしてください。

**Electron Density / ESP** は、電子密度、スピン密度、または電子密度の等値面に色付けした静電ポテンシャルを表示します。

- ポテンシャルは、既定では負の部分が赤です。**Fit to Surface** で色の範囲を面上の値に合わせます。
- 計算した結果は、**Regenerate** を押すまで再利用します。
- MP2、結合クラスター、TD-DFT の後の密度は、SCF 軌道のものです。

**Density of States** は、軌道エネルギーから状態密度を描きます。α と β は上下に分けます。構造最適化の出力では、GAMESS が出力した最後の仮想軌道までになります。

### 振動と熱化学

**Frequencies** は、すべての振動を GAMESS 自身のモード番号で一覧にし、アニメーションで表示します。IR 強度と、`RUNTYP=RAMAN` による Raman 活性を表示します。GAMESS の番号は回転と並進も数えるので、最初の振動はたいてい 7 番です。1 つのジョブが振動数を複数回計算している場合は、**Frequency Set** で選びます。最初は最後の組を表示します。

**Thermochemistry** は、ZPE、エンタルピー、Gibbs エネルギー、エントロピー項を一覧にします。負の振動数はすべて虚振動として数えます。10 cm⁻¹ より小さいものには数値誤差の可能性があると表示するので、振動そのものを確認してください。

### スペクトルと磁気的性質

**TD-DFT** は、励起状態を多重度付きで一覧にし、吸収スペクトルを描きます。GAMESS の振動子強度は length gauge だけなので、velocity gauge と CD はありません。

**NMR** は、GIAO 遮蔽定数からスティックスペクトルを描きます。ゴースト中心（NICS の計算点など）は、スペクトルと組成式から除きます。**Auto Merge** は、対称性や速い回転で等価になる原子をまとめて統合し、そのまま保存します。ジアステレオトピックな水素や、アミドの 2 つのメチル基は統合しません。GAMESS は J 結合を出力しないため、ピークは多重線になりません。

**Spin-Orbit Coupling** は、CI 状態間の結合定数と、混合後の状態を一覧にします。

**Properties at Nuclei** は、核位置のスピン密度、電子密度、静電ポテンシャル、電場、電場勾配を一覧にします。

### 電荷、結合、エネルギー

**Atomic Charges** は、Mulliken と Lowdin の電荷、`$ELPOT`/`$PDC` によるフィット ESP 電荷を読みます。

**Dipole Moment** は、双極子をプログラムの出力どおりの向きの矢印で表示します。**Reverse vector** で反転し、**Anchor** で基準点を、**Position** で矢印の中点、根元、先端のどれをそこに置くかを選びます。MP2、CCSD、励起状態の密度によるときは、その名前を表示します。

**Bond Analysis** は、Mayer 結合次数を表示します。NBO の表はありません。

**Energy Components** は、MP2、SCS-MP2、CCSD、CCSD(T) のエネルギーを表示します。

**Interaction Energy (EDA)** は、LMOEDA、CMOEDA、Kitaura-Morokuma のエネルギー分割を表示します。

**Solvation** は、PCM と SMD のエネルギー項と設定を表示します。

**Properties** は、回転定数、四極子・八極子モーメント、分極率、超分極率を一覧にします。

-----

## 2. 入力のキーワード

| 解析 | 入力 |
| :--- | :--- |
| すべての軌道の 3D 表示 | `$CONTRL NPRINT=7 $END` と一点計算 |
| フィット ESP 電荷 | `$ELPOT IEPOT=1 WHERE=PDC OUTPUT=BOTH $END` と `$PDC PTSEL=CHELPG CONSTR=CHARGE $END` |
| 振動数 | `RUNTYP=HESSIAN` |
| Raman | `RUNTYP=RAMAN` と、Hessian の punch ファイルからの `$HESS` と `$DIPDR` |
| TD-DFT | `TDDFT=EXCITE` と `DFTTYP` |
| NMR | `RUNTYP=NMR`、1 コアで。RHF のみ |
| CCSD・CCSD(T) | `CCTYP=` と、0 より大きい `$SYSTEM MEMDDI` |

MO ウィンドウには、軌道用のキーワードをクリップボードにコピーするボタンがあります。これらの入力は [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro-JP) で作れます。

-----

## 3. コマンドライン

```bash
moleditpy -r gamess_result_analyzer parse job.log                 # 要約
moleditpy -r gamess_result_analyzer parse job.log --json -s thermal -s frequencies
moleditpy -r gamess_result_analyzer xyz job.log -o final.xyz      # 最終構造
moleditpy -r gamess_result_analyzer xyz job.log --all -o path.xyz # 全ステップ
```

エディターも Qt のウィンドウも開きません（MoleditPy 5.3.0 以降。プラグインを含むフォルダーから `python -m gamess_result_analyzer ...` としても使えます）。

-----

## 4. 関連ページ

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md)、[Changelog](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer/blob/main/CHANGELOG.md)
- [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro-JP)、[Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP)、[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)

-----

*このページは **GAMESS Result Analyzer v2.7.0** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
