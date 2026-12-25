# Plugin: GAMESS Result Analyzer（日本語）

> [!WARNING]
> **v1.x 以前をお使いの方は v2.0.0 へ更新してください。** 以前のバージョンには、画面上ではもっともらしい見た目になり目視では気づけない不具合（Wrong results）がありました。デカルト `f`/`g` 軌道の規格化・順序の誤り、小さな虚振動の黙殺、未収束最適化・DRC・IRC における座標・軌道の取り違えなどが含まれます。**v2.0.0** へ更新し、旧版で作成した MO キューブ・図・エクスポートを確認・再生成してください。現在は実際の GAMESS 2024 R2 出力および PySCF クロスチェックによる自動回帰テストを全機能に追加しています。
>
> **v2.2.0 以前をお使いの方は v2.3.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 同じファイル名で再計算した後の軌道キューブ（古い軌道が表示される）、MP2 の hessian や、最後の hessian の後も続いた最適化のエンタルピーと Gibbs エネルギー、開殻の NBO 電荷と、NBO を複数回実行したジョブの NBO の表、0.000 eV と表示される CASSCF の軌道エネルギー、FMO 計算の電荷と多重度。該当する出力は v2.3.0 で開き直し、図とエクスポートを作り直してください。
>
> **v2.3.0 以前をお使いの方は v2.4.0 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: MP2 IRC の鞍点、`RUNTYP=SURFACE` 計算、数値 hessian で始まる MP2 の構造探索・数値勾配の最適化・coupled-cluster の hessian のエネルギー、エンタルピー、Gibbs エネルギー、開殻計算の NBO の表、CIS 計算の電荷・結合次数・双極子モーメント（励起状態の値が表示される）、収束しなかった SCF のエネルギー（0 と表示される）。該当する出力は v2.4.0 で開き直し、図とエクスポートを作り直してください。
>
> **v2.5.1 以前をお使いの方は v2.5.2 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: PCM・SMD 計算の双極子モーメント（分子と空洞表面の電荷を合わせた値が表示される）、Morokuma 解析と `RUNTYP=FFIELD` のエネルギー、`NUMGRD=.TRUE.` を使った `RUNTYP=GRADIENT` のエネルギー・構造・軌道、同じフォルダーに同名の `.log` と `.out` がある場合の軌道キューブ。また、v2.5.2 から軌道番号は GAMESS の出力と同じ 1 始まりです（出力の MO 8 は、以前は「7」と表示されていました）。
>
> **v2.4.0 以前をお使いの方は v2.4.1 へ更新してください。** 次の場合に、エラーなしで誤った結果が表示されていました: 励起状態の Hessian（TD-DFT・MRSF・spin-flip・CIS）のエンタルピーと Gibbs エネルギー（基準の SCF エネルギーに加算されていた）、TD-DFT・spin-flip・MRSF の電荷・結合次数・双極子（励起状態の値が断りなく表示される）、`RUNTYP=MEX` のエネルギー・多重度・スピン（2 番目の状態の値が表示される）。該当するファイルは v2.4.1 で開き直し、書き出しを作り直してください。

**GAMESS Result Analyzer** は、GAMESS (US) の出力（`.log`、`.out`）を読み、軌道、基準振動、スペクトル、電荷、最適化経路を解析ウィンドウで表示します。MoleditPy のウィンドウの隣で動き、軌道・基準振動・最適化ステップを選ぶと MoleditPy の 3D 表示が追従します。パーサーと軌道エンジンは GAMESS 2024 R2 の実際の出力で確認しています。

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

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![MoleditPy with the GAMESS Result Analyzer open on a benzene optimization and Hessian](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_gamess_result_analyzer/main/img/main.png)

-----

## 1. 解析

メインウィンドウには解析ごとのボタンがあり、出力にそのデータがあるときに有効になります。

- **SCF の推移**：ジョブ中のすべての SCF（RHF、UHF、ROHF）について、反復回数に対するエネルギー。
- **分子軌道**：HOMO/LUMO を示したエネルギー準位と、制限・非制限波動関数の 3D 等値面（デカルト `s`〜`i` 殻、`21H`/`28I` および GAMESS の番号なしラベル対応、2.0.0 から PySCF と照合済み）。**Compare MOs** で最大 4 つの軌道を並べられます。2.2.0 からは、複数軌道のキューブ生成が基底評価共有＋並列処理と書き出し最適化により約 3〜3.5 倍高速化（出力は完全一致）され、MO プリセットに Grid Resolution と Calc Boundary Margin も保存・復元されます。
- **最適化**：ステップに対するエネルギー。アニメーションと GIF 書き出し付き。 2 つの座標を動かすスキャンは 2D エネルギーマップで表示されます。**Graph Settings...** に、絶対/相対エネルギー・単位・対数表示・X 軸のほか、タイトル、軸ラベル、文字サイズ、色、等高線の数、線上の数値、軸の入れ替え、エネルギー上限をまとめました。変更はすぐ反映され、グラフの設定は次回も使われます。**Unselect** で、選択中の点の印を消してからグラフを保存できます。
- **力**：各構造の勾配。
- **原子電荷**：Mulliken、Lowdin、`$ELPOT`/`$PDC` によるフィット ESP 電荷。
- **双極子モーメント**：構造上のベクトルとして表示。向きはプログラムの出力どおりで、**Reverse vector** で反転できます（以前のバージョンで保存した反転設定は引き継ぎます）。**Anchor** で基準点を幾何重心・質量中心・核電荷中心・座標原点から選び、**Position** で矢印の中点（デフォルト）・根元・先端のどれをそこに置くかを選びます。軸の太さ **Width** は Å 単位で一定なので、大きな双極子でも太い矢印が構造を隠しません。
- **振動数**：IR 強度付きの基準振動と、`RUNTYP=RAMAN` による Raman 活性をアニメーション表示。小さな虚振動を含め、すべての振動を一覧に表示します（1.5.1。それ以前は先頭の 6 本または 5 本が ±20 cm⁻¹ 以内だと隠していたため、柔らかい分子の低い振動が隠れることがありました）。Mode 列には、各 FREQUENCY 列の上に出力される GAMESS 自身のモード番号を表示します。回転・並進も数に含むので、最初の振動はたいてい 7 です（1.5.2。それ以前は振動を 0 から数えていました）。 1つのジョブが振動数を複数回計算している場合（`HESS=CALC` や `IHREP` 付きの探索と `HSSEND`）、**Frequency Set**（2.3.0）でどの組をモード一覧・スペクトル・3D 矢印に表示するか選べます。最初は最後の組を表示します。
- **熱化学**：ZPE、エンタルピー、ギブズエネルギー、エントロピー項。**虚振動**（1.5.0）：負の振動数はすべて虚振動として数え、GAMESS が回転・並進とした範囲のモードは位置で除いてから数えます。値は表・ステータス表示・CLI の要約に一覧します。10 cm⁻¹ より小さいものも数えたうえで、数値誤差の可能性がある旨（モードを確認するよう）を添えます。0.1.1〜1.4.0 はこれを黙って除いていたため、小さな虚振動のある構造が極小と表示されていました。これらの版で読んだ極小構造は確認し直してください。
- **TD-DFT**：励起状態とシミュレートした吸収スペクトル。1.4.0 から、各状態に多重度を付けます。閉殻参照では計算の `$TDDFT MULT`（`TRIPLET = T` なら 3）、UHF/ROHF では基底状態の多重度です。
- **NMR**：GIAO 遮蔽定数とスティックスペクトル。1.4.0 から、ゴースト中心（核電荷 0、NICS の点など）を区別します。ウィンドウには実在の核だけを表示し、組成式に X として出さず、読み取ったデータには各ゴースト点を NICS 値（−σ）付きで載せます。
- **結合解析**：Mayer 結合次数。
- **post-HF エネルギー**：MP2、SCS-MP2、CCSD、CCSD(T) と分散補正。
- **Electron Density / ESP**（2.5.0、`Analysis` メニュー）: 電子密度、スピン密度、電子密度の等値面に色付けした静電ポテンシャル（ESP）を表示します。等値、色、不透明度、グリッドは、それぞれ別に設定できます。計算結果は保存され、**Regenerate** を押すまで再利用されます（2.5.3。ESP は等値面の値ごとに保存）。使われたグリッドもウィンドウに表示されます。ESP のカラーマップは Mapped Cube Viewer と同じで（既定は `jet_r`、負が赤）、色の範囲は変更でき、**Fit to Surface** で面上の値に合わせられます。占有軌道から計算し、MP2、結合クラスター、TD-DFT の後は SCF 軌道のものになります。結果は GAMESS 自身が書くグリッド（`$ELDENS`、`$ELPOT`、全格子点で比較） に一致します（[リリースノート](https://github.com/HiroYokoyama/moleditpy_gamess_result_analyzer/releases/tag/v2.5.0)を参照）。
- **Density of States**（2.5.0）: 軌道エネルギーからの全状態密度。α と β は上下に分けて描きます。構造最適化の出力では、GAMESS が出力した最後の仮想軌道までを描きます。
- **Properties at Nuclei**（2.5.0）: 核位置のスピン密度、電子密度、静電ポテンシャル、電場、電場勾配。
- **Interaction Energy (EDA)**（2.5.0）: LMOEDA、CMOEDA、Kitaura-Morokuma のエネルギー分割。
- **Spin-Orbit Coupling**（2.5.0）: CI 状態間の結合定数と、混合後の状態。
- **Solvation**（2.5.0）: PCM と SMD のエネルギー項と設定。
- **Properties**（2.5.0）に、回転定数、四極子・八極子モーメント、分極率、超分極率を追加しました。

`.log` と `.out` はほかのプログラムと共通の拡張子なので、まずヘッダーを確認し、ほかのプログラムの出力はそれを扱うプラグインに渡します。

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

## 利用上の注意

次の点は GAMESS が出力する内容によるものです。

- J 結合がないため、NMR は多重線のないスティック表示です。
- TD-DFT の振動子強度は length gauge だけで、velocity gauge と CD はありません。
- NBO の表も緩和スキャンの表示もありません（GAMESS にスキャンのキーワードがないため）。
- 最適化の後、GAMESS は最終構造で占有軌道と一部の仮想軌道だけを再出力します。すべてを見るには `NPRINT=7` で一点計算をしてください。

すべての機能は、リポジトリのテストにある実際の GAMESS のジョブで確認しています。軌道は実空間グリッド上で正規直交性を確かめ、RHF/6-31G(d) の水を Gaussian 16 と比べています。

-----

## 4. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [GAMESS Input Generator Pro](./Plugin-GAMESS-Input-Generator-Pro-JP)、[Gaussian Result Analyzer](./Plugin-Gaussian-Result-Analyzer-JP)、[ORCA Result Analyzer](./Plugin-ORCA-Result-Analyzer-JP)

-----

*このページは **GAMESS Result Analyzer v2.5.3** を対象に、2026-12-25 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
