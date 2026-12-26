# Plugin: ORCA Result Analyzer（日本語）

> [!WARNING]
> **v5.5.2 以前をお使いだった方は更新してください。** `f`・`g` 関数を含む MO の等値面とキューブが誤っていました。v3.11.1 までは関数の形が、v5.5.2 までは `f(±3)`・`g(±3)`・`g(±4)` の符号が誤っていました（v5.6.0 で修正）。`s`・`p`・`d` 関数は正常です。`f`・`g` 関数を含む基底で作成した MO キューブと図は作り直してください。

**ORCA Result Analyzer** は、ORCA の出力ファイル（`.out`）を開き、収束、軌道、振動、スペクトル、電荷などの結果をグラフ、表、3D で表示します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_orca_result_analyzer_plugin`](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.out` ファイルオープナー（ドラッグ&ドロップまたは `File ▸ Import`）+ `Extensions ▸ ORCA Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6, matplotlib, Pillow, scipy |

プラグインの一覧は [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. ファイルを開く

ORCA の `.out` ファイル、またはそれが入ったフォルダーを MoleditPy にドロップします。`Extensions ▸ ORCA Result Analyzer` から **Select File** で開くこともできます。よく使う結果のボタンが並んだウィンドウが開きます。すべての項目は `Analysis` メニューにあります。それぞれ別のウィンドウで開くので、複数の結果を並べて見られます。

- **Shift+クリック**: 一部のボタンは、Shift+クリックで別のウィンドウを開きます。Shift を押している間は、ボタンの表示がその名前に変わります。**MO Analysis** は電子密度 / ESP、**Forces** は収束のグラフ、**Atomic Charges** は結合の解析、**Dipole Moment** は Properties、**Thermochemistry** はエネルギー成分、**NMR** は EPR、**Select File** はフォルダーの選択です。
- **ショートカット**: Ctrl+O でファイル、Ctrl+D でフォルダーを開き、Ctrl+R で再読み込み、Ctrl+Shift+O で出力をテキストとして表示、Ctrl+W でウィンドウを閉じます。表は Ctrl+C でコピーできます。
- **1 つのファイルに複数のジョブがある場合**（`$new_job`、compound ジョブ）: ORCA のバージョンの下に、`Job 1: B3LYP def2-SVP` のような項目のドロップダウンが現れます。最初は最後のジョブを表示します。別のジョブを選ぶと、開いている結果のウィンドウを閉じ、そのジョブの構造と結果に切り替わります。
- 表示のプリセット、NMR の参照値、保存したピークのマージは次回も使われます。

-----

## 2. 収束と構造

**SCF Trace** は、ファイル内のすべての SCF サイクルのエネルギーをグラフにします。拡大、移動、保存ができます。

**Optimization / Scan** は、各ステップのエネルギーをグラフにします。

- 点をクリックするとその構造を読み込みます。アニメーションとして再生し、GIF に保存することもできます。
- エネルギーは絶対値と相対値を選べ、単位は kJ/mol、kcal/mol、eV、Eh です。
- 2 つの座標のスキャンは 2D のエネルギーマップになります。3 つ以上の場合は、マップにする 2 つと、残りを固定する値を選びます。
- **Graph Settings...** で、タイトル、文字、色、等高線、エネルギーの上限を設定します。**Unselect** は、グラフを保存する前に選択中の点の印を消します。

**Forces** は、各原子にかかる力をステップごとに矢印で表示します。ORCA の収束条件は、満たしたものを緑、満たしていないものを赤で示します。全ステップの収束条件のグラフは `Analysis ▸ Convergence Thresholds` で開きます。

-----

## 3. 軌道と電子密度

ここのウィンドウは出力の内容から軌道を計算するので、基底関数と MO 係数の出力が必要です（例: `Print[P_Basis] 2`）。足りない場合は警告を表示します。

**MO Analysis** は、軌道のエネルギーと占有数を HOMO/LUMO の印付きで一覧にし、選んだ軌道を等値面で表示します。`s` から `i` までの関数に対応します。色、等値、スタイル、グリッドはプリセットとして保存できます。

**Compare MOs**（表の右クリックメニュー）は、最大 4 つの軌道を同時に表示します。**Sync Iso** で等値をそろえます。

**Electron Density / ESP**（`Analysis` メニュー）は、電子密度、スピン密度、または電子密度の等値面に色付けした静電ポテンシャルを表示します。

- ポテンシャルは、既定では負の部分が赤です。**Fit to Surface** で色の範囲を面上の値に合わせます。最小値と最大値は a.u. と kcal/mol で表示します。
- 計算した結果は、**Regenerate** を押すまで再利用します。
- MP2 や結合クラスターの後の密度は、参照軌道のものです。

**Density of States**（`Analysis` メニュー）は、軌道エネルギーから状態密度を描きます。α と β は上下に分けます。

-----

## 4. 振動と熱化学

**Frequencies** は振動を一覧にし、アニメーションと構造上の矢印で表示します。

- スペクトルウィンドウで、IR、Raman、VCD を、スティックとガウス関数で幅を付けた曲線で表示します。
- **Dipole Change** タブは、IR 活性の振動で双極子が動く向きを表示します。
- 1 つのジョブが振動数を複数回計算している場合は、**Frequency Set** で選びます。最初は最後の組を表示します。

**Thermochemistry** は、電子エネルギー、ZPE、エンタルピー、Gibbs エネルギーを一覧にします。補正項の内訳も表示できます。**Energy unit** で表全体の単位を換算し、コピーと CSV 出力も表示中の単位に従います。

負の振動数は、ORCA と同じくすべて虚振動として数えます。10 cm⁻¹ より小さいものには数値誤差の可能性があると表示するので、振動そのものを確認してください。

-----

## 5. スペクトル

**TDDFT** は、吸収と CD のスペクトルを描きます。幅は調整できます。すべての状態を多重度付きで読み取りますが、描くのは基底状態と同じ多重度のものだけです。**States** で、スピン軌道補正後のスペクトルに切り替えます。

**NMR** は、参照値（組み込みのもの、または自分で追加したもの）に対するスティックスペクトルを核種ごとに描きます。

- ピークを選ぶと 3D の原子が、原子を選ぶとピークが強調されます。
- **Auto Merge** は、対称性や速い回転で等価になる原子をまとめて統合し、そのまま保存します。ジアステレオトピックな水素や、アミドの 2 つのメチル基は統合しません。手動でも統合でき、その場合は **Save Merges** で保存します。統合したピークの結合定数は 1 組になります。置換ベンゼンの水素の分裂を見るときは、統合を解いてください。
- **Simulate Coupling** は J カップリングの多重線を一次で描きます。既定ではオフです。
- **Second Order** はスピンハミルトニアンから計算し、近いピークどうしのルーフ効果や余分な線も再現します。等価な原子は先に統合してください。結合したピークの組が 100 を超えると **Calculate** を押すまで計算しません。計算は途中でキャンセルできます。最新の結果は出力の隣に `<名前>-nmr_second_order.npz` として残り、次に開いたときに復元されます。
- ゴースト原子（NICS の計算点）は水素として数えません。[ORCA NICS Analyzer](https://github.com/HiroYokoyama/moleditpy_orca_nics_analyzer) を入れていれば、`Analysis ▸ NICS Analysis...` で開いているファイルをそのまま渡せます。

**Vibronic Spectrum (ESD)**（`Analysis` メニュー）は、吸収、蛍光、りん光のスペクトルと、その Franck-Condon / Herzberg-Teller 成分、速度定数を表示します。曲線は、出力の隣にある ORCA の `.spectrum` ファイルから読みます。

**EPR / Mössbauer**（`Analysis` メニュー）は、g 行列、ゼロ磁場分裂、超微細結合、電場勾配、四極子分裂、核位置の電子密度、交換相互作用 J を一覧にします。

**Spin-Orbit Coupling / NTO**（`Analysis` メニュー）は、一重項と三重項の間の行列要素と、自然遷移軌道を一覧にします。

-----

## 6. 電荷、結合、エネルギー

**Atomic Charges** は、ファイルにある電荷（Mulliken、Löwdin、Hirshfeld、Mayer、CHELPG、MBIS、RESP、NBO）を一覧にし、原子を電荷で色分けします。

**Dipole Moment** は、双極子を ORCA の出力どおりの向きの矢印で表示します。**Reverse vector** で反転し、**Anchor** で基準点を、**Position** で矢印の中点、根元、先端のどれをそこに置くかを選びます。励起状態の密度も出力されているときは、**Density** で基底状態と切り替えられます。

**Bond Analysis**（`Analysis` メニュー）は、Mayer 結合次数と NBO の結果（軌道と混成、E(2) ドナー–アクセプター相互作用、占有数、電子配置、NAO、結合の曲がり）を表示します。ファイルに含まれる項目のタブだけが現れます。行を選ぶと 3D の原子が強調されます。

**Energy Components**（`Analysis` メニュー）は、MP2 と結合クラスターの参照、相関、三重励起のエネルギーを表示します。

**Properties**（`Analysis` メニュー）は、スピン汚染 ⟨S²⟩、分散補正、回転定数、四極子モーメント、分極率、計算時間を表示します。

`Analysis` メニューには次の項目もあります。

- **Solvation**: CPCM、SMD、MOIST のエネルギー項と設定、ORCA 7 の GSOLV のまとめ。
- **Interaction Energy (EDA / LED)**: EDA-NOCV の各項とチャネル、局所エネルギー分割。
- **Conformers (GOAT)**: エネルギーとボルツマン分布。`.finalensemble.xyz` が出力の隣にあれば、選んだ配座を表示します。

-----

## 7. コマンドライン

MoleditPy 5.3.0 以降では、ウィンドウを開かずに出力を読めます。画面のないサーバーでも動きます。

```
moleditpy -r orca_result_analyzer parse job.out                 # 要約
moleditpy -r orca_result_analyzer parse job.out --job 1         # ファイル内の前のジョブ
moleditpy -r orca_result_analyzer parse job.out --json          # 全データを JSON で
moleditpy -r orca_result_analyzer parse job.out --json -s scf_energy -s thermal -o job.json
moleditpy -r orca_result_analyzer xyz job.out                   # 最終構造
moleditpy -r orca_result_analyzer xyz job.out --all -o traj.xyz # 全ステップ
```

- `-s` は指定した項目だけに絞り、`-o` はファイルに書きます。項目名は要約の最後に並びます。
- `xyz --all` は、スキャンや IRC の各点を、なければ最適化の各サイクルを書きます。
- ファイルを読めない場合や、何も読み取れなかった場合は、終了コード 1 で終わります。
- `orca_result_analyzer` フォルダーを含むフォルダーからなら、`python -m orca_result_analyzer parse job.out` でも動きます。

-----

## 8. 関連ページ

- [Scientific validation](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/docs/SCIENTIFIC_VALIDATION.md) — 数値検証の範囲と残る制約
- [Changelog](https://github.com/HiroYokoyama/moleditpy_orca_result_analyzer_plugin/blob/main/CHANGELOG.md) — 版ごとの変更点
- [Plugin: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — `.inp` ファイルの作成
- [File Formats and Import/Export](https://github.com/HiroYokoyama/python_molecular_editor/wiki/File-Formats-and-Import-Export-JP)
- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧

-----

*このページは **ORCA Result Analyzer v6.8.0** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
