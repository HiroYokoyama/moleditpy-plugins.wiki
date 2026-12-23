# Plugin: VASP Result Analyzer（日本語）

> [!WARNING]
> **v0.4.1 以前をお使いの方は v0.4.2 へ更新してください。** v0.4.1 以前には、エラーを出さずに誤った値を表示する不具合（`Wrong results`）がありました。
> - **機械学習力場を使った計算（ML_LMLFF）**：力場で進めたステップを読み飛ばしていました。学習中の計算ではステップの大半が抜け、時間軸も誤っていました。
> - **Langevin 熱浴やセルが動く MD**：温度が高すぎました（8 原子のセルで 283 K が 325 K）。
> - **モーメントを固定した計算（NUPDOWN）**：片方のスピンのフェルミ準位を、ギャップ・バンド・DOS で両方のスピンに使っていました。
> - **KPOINTS_OPT を使った計算の射影 DOS**：SCF のメッシュではなく、バンド経路の DOS を表示していました。
> - **Energy (σ→0)**：分散力補正（IVDW）のエネルギーが抜けていました。また、圧力を指定した計算（PSTRESS）では PV を含んだ値になり、エンタルピーを自由エネルギーと表示していました。
> - **非自己無撞着バンド計算のファットバンド**：その計算自身の E-fermi を 0 にしていました。
> - **スピンの上下が縮退した系のバンドギャップ**：「spin-flip」と表示することがありました。
> - **体積データ**：ファイルを読めなかったとき、前のデータをそのファイルの名前で表示・出力していました。
>
> **v0.2.1 以前をお使いの方は v0.2.2 以降へ更新してください。** 以前のバージョンには、エラーを出さずに誤った値を表示する不具合（`Wrong results`）がありました。
> - **有限変位フォノン計算（IBRION 5/6）**：エネルギー・構造・バンド・DOS が、最後に計算された変位構造のものになっていました（0.2.0 以前）。
> - **非自己無撞着バンド計算**：その計算自身の E-fermi を基準にバンドを表示していました。
> - **DFPT 計算**：イオンの ε(ω) を、電子の誘電関数として eV 軸で表示していました。
> - **ALGO=CHI のブロック**：screened Coulomb potential（ε⁻¹ − 1）を ε として描いていました。
> - **セル緩和**：力だけで収束と判定していました。
> - **力の収束判定**：各原子の力のノルムではなく、最大の直交座標成分で判定していました（0.2.0 以前）。
> - **非直交セルの selective dynamics**：一部固定の原子を自由として扱っていました。
> - **MD**：固定原子を含む系の温度と、POTIM 1 つ分ずれた時間軸。
> - **SCF の推移**：最後の電子ステップが抜けていました。
> - **ISPIN = 2 のスピン間バンドギャップ**：「直接」と表示していました。
>
> これらの計算の結果を確認し直してください。

**VASP Result Analyzer** は、VASP の `vasprun.xml` を読み込み、MoleditPy の 3D ビューの横にモードレスの解析ウィンドウで表示します。対応する内容：
- 構造と単位胞、スーパーセル表示
- SCF の推移
- 最適化 / MD 軌跡（力・応力・セル変化を含む）
- バンド構造とバンドギャップ、DOS
- 計算設定とエネルギー内訳
- 同じファイルに VASP が書き込むポストプロセス結果：射影 DOS、ファットバンド、IR 強度付きの Γ 点フォノンモード、誘電関数

同じフォルダの `OUTCAR`・`OSZICAR` は、同じ計算のものであれば読み込み、エラーメッセージ・収束判定・正確な磁化に使います。パーサとウィンドウは、実際の VASP 6.5.1 の計算 60 件で検証しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_vasp_result_analyzer`](https://github.com/HiroYokoyama/moleditpy_vasp_result_analyzer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `vasprun.xml` のオープナー（同じフォルダの `OUTCAR`、`OSZICAR` などのドロップでも開きます）+ `Extensions ▸ VASP Result Analyzer` |
| 追加の依存関係 | RDKit, PySide6-Essentials, matplotlib, Pillow |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

![MoleditPy with the analyzer open on a silicon vc-relax run, shown as a 3 x 3 x 3 supercell](https://raw.githubusercontent.com/HiroYokoyama/moleditpy_vasp_result_analyzer/main/img/main.png)

-----

## 1. 解析機能

- **ファイルを開く**：次のいずれかの方法で開きます。
  - `vasprun.xml` を **File ▸ Open** で開く。
  - MoleditPy または解析ウィンドウにドロップする（同じフォルダの `OUTCAR`、`OSZICAR`、`CONTCAR` などでも可）。
  - `Extensions ▸ VASP Result Analyzer` から開く。

  ほかの `.xml` ファイルは、それを扱うプラグインに渡します。大きなファイルは、キャンセル可能な進捗ダイアログを表示しつつ、バックグラウンドのスレッドで読み込みます。
- **構造・単位胞・スーパーセル**：最終構造とセルのボックスを 3D ビューに表示し、ほかの周期系プラグイン向けに `moleditpy_cell` として分子に記録します。スーパーセルは a × b × c に繰り返して表示できます。
- **状態**：次のいずれかを表示します。
  - 正常終了
  - SCF 未収束（NELM に到達）
  - 構造未収束
  - STOPCAR による停止
  - VASP が出したエラー
  - 実行中：書き込み途中のファイルでも、完了したイオンステップはすべて読み込みます。

  improved dimer（IBRION 44）は鞍点探索として扱い、OUTCAR が収束を示した場合のみ収束とします。IRC（IBRION 40）は経路として表示します。
- **Properties**：計算設定、エネルギー、エネルギー内訳、k 点と重み、OUTCAR のサイトごとの電荷と磁気モーメント、空間群（オプションの spglib がある場合）。
- **SCF の推移**：イオンステップごとに、各電子ステップのエネルギーを表示します。OSZICAR とステップ単位で一致します。
- **最適化 / MD**：
  - イオンステップごとのエネルギー、最大力（非直交セルの selective dynamics を含め、VASP の EDIFFG 判定と同じ方法）、セル
  - MD の温度と保存エネルギー。機械学習力場の計算にも対応し、原子の位置は同じフォルダの `XDATCAR` から読みます。
  - 3D 再生と GIF 出力
  - 単位は eV・kJ/mol・kcal/mol・Hartree から選べます。
  - MD では **RDF / MSD** タブ：任意の元素対の g(r) と配位数、元素ごとの平均二乗変位と、その傾きからの拡散係数。
- **力**：原子ごとの力（eV/Å）。selective dynamics で固定された成分も示します。
- **バンド・バンドギャップ・DOS**：
  - 固有値と k 点の重みからバンドを描きます。同じフォルダの line-mode `KPOINTS` から経路ラベル（L、Γ、X など）を付けます。
  - ハイブリッド（HSE）計算の重み 0 の経路点と、VASP 6 の `KPOINTS_OPT` の経路もバンド構造として描きます。
  - VBM/CBM マーカー付きで直接・間接ギャップを表示します。ISPIN = 2 ではスピン間ギャップ、GW 計算では準粒子ギャップを表示します。
  - 経路に沿ったバンドの曲率から、VBM・CBM の有効質量を端の両側について表示します。経路が粗すぎる値は括弧付きです。
  - DOS はスピン分解で表示します。
- **ポストプロセス**（ファイルにデータがあれば有効）：
  - **射影 DOS**（LORBIT）：原子・元素・軌道ごと、スピンごと。
  - **ファットバンド**（LORBIT）：軌道の重みをマーカーの大きさで表示し、OUTCAR の軌道電荷も表示します。
  - **Γ 点モード**（IBRION 5–8）：
    - cm⁻¹・THz・meV での振動数
    - Born 有効電荷からの IR 強度、ε∞ とイオン寄与の ε
    - 変位の矢印、アニメーション、GIF
  - **誘電関数**（LOPTICS、LEPSILON、ALGO=CHI）：
    - 方向ごとの ε1・ε2・損失関数
    - IBRION 7/8 のイオンの ε(ω)（cm⁻¹ 軸）
    - ALGO=CHI の screened Coulomb のブロック（ε⁻¹ − 1 として表示）
  - **体積データ**（`vasprun.xml` と同じフォルダの CHGCAR・AECCAR0/2・PARCHG・LOCPOT・ELFCAR）：
    - 任意のセルベクトル方向の面平均と、電子数としての積分
    - LOCPOT では、スラブの真空準位と仕事関数（真空にプラトーがない場合や SCF 未収束の場合は警告）
    - 電荷密度差（全体 − 部分）と、Bader 解析用の AECCAR0 + AECCAR2
    - Gaussian cube 形式・VASP 形式でのエクスポート
  - **弾性定数**（IBRION 6、ISIF 3）：OUTCAR の全体・イオン固定・イオン緩和寄与のテンソル（GPa、Voigt 順）、Voigt / Reuss / Hill の体積弾性率と剛性率、ヤング率、ポアソン比、異方性指数、Born の安定性。
  - **NEB**：計算フォルダ（像のフォルダ 00、01、…）を開くと、反応座標に沿った各像のエネルギー、接線方向の力、最も高い像からの順・逆方向の障壁を表示し、各像を 3D ビューに表示できます。
- **エクスポート**：表・グラフの CSV、グラフ PNG、GIF アニメーション、および **File ▸ Export Structure** からの構造出力。
- **コマンドライン（ヘッドレス）**：`moleditpy -r vasp_result_analyzer parse vasprun.xml [--json]` でサマリーまたは解析データを出力し、`xyz vasprun.xml` で構造を書き出します。

-----

## 2. 利用上の注意

- 開くのは `vasprun.xml` です。OUTCAR・OSZICAR などのほかの出力ファイルは、`vasprun.xml` を補うためだけに読み込みます。これらのファイルをドロップすると、同じフォルダの `vasprun.xml` を開きます。
- 分子軌道（MO）ウィンドウはありません（VASP は平面波基底です）。CHGCAR・PARCHG などの体積データは、体積データのウィンドウから `.cube` に出力して Cube File Viewer で開けます。
- 体積データのファイルは VASP が書いたままの形で読みます。gzip で圧縮したものは先に展開してください。
- POTCAR は VASP のライセンスデータです。このプラグインは POTCAR を必要とせず、読み込みもしません。

-----

## 3. See also

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [VASP Input Generator](./Plugin-VASP-Input-Generator-JP)、[Quantum ESPRESSO Result Analyzer](./Plugin-Quantum-ESPRESSO-Result-Analyzer-JP)、[Cell Editor](./Plugin-Cell-Editor-JP)、[Large System Viewer](./Plugin-Large-System-Viewer-JP)

-----

*このページは **VASP Result Analyzer v0.4.3** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
