# プラグイン: CP2K Input Generator

**CP2K Input Generator** は、分子や周期構造から [CP2K](https://www.cp2k.org/) の **Quickstep** 電子状態計算モジュール用入力ファイルを生成するプラグインです。MOLOPT 基底関数と GTH 擬ポテンシャルの自動ペアリング、絶縁体・金属に応じた2種類の SCF 戦略、リアルタイム入力プレビューを提供します。

> [!WARNING]
> **v0.14.1 以前をお使いの方は v0.14.3 へ更新してください。** 以前のバージョンでは、次の場合にエラーなしで誤った入力が書き出されることがありました。
> - **ダイアログを開いたまま分子を変更した場合**（3D ビューで原子を動かすなど）に、変更前の構造が書き出されていました。
> - **電荷の自動設定**: スーパーセルに 1 個分の電荷しか付かない、または 3D 表示後に電荷が 0 になっていました。
> - **CIF ファイル**: 磁気構造の CIF は非対称単位だけが読まれ、元素記号の列がない `HO1` や `CD1` というラベルはホルミウムやカドミウムと読まれ、読めない行は無視されていました。
> - **3D ビューに表示した結晶**が、ダイアログを開き直すと真空箱の中のクラスターとして扱われていました。
> - **基本単位格子への変換**で、最大 0.1 Å の実際の歪みが消えていました。
> - **k 点メッシュの自動設定**: 六方格子と fcc の基本格子で偶数になり、結晶の対称性が崩れていました（グラフェンの等価な結合が等しくならない）。奇数になりました。
> - **スラブや分子の CELL_OPT** で真空層が固定されていませんでした。また、CELL_OPT のすべての入力で応力テンソルの指定が抜けていました。
> 
> 該当する入力は作り直してください。
>
> 0.14.1 より前のバージョンは、ICSD の CIF ファイルをエラーなしで誤って読み込んでいました。ICSD は 0 を `.` と書くため、そのサイトが捨てられ、原点や座標面上の原子がすべて消えていました（KMnF3 が K 1 個になる）。また、`Wat` というラベルのサイトが酸素ではなくタングステンとして読まれていました。古いバージョンで ICSD の CIF から入力を作った場合は、0.14.1 以降で CIF を読み直して入力を作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_cp2k_input_generator`](https://github.com/HiroYokoyama/moleditpy_cp2k_input_generator) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ CP2K Input (Quickstep)...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 構造の入力元

以下の4通りの入力元に対応しています：

1. **現在の分子 (Current Molecule)**: MoleditPy エディタで開いている分子を直交セルに配置し、真空層マージンを設定可能。ゴースト原子・ダミー原子（NICS プローブの `Bq`・`H:`、`*`）は除外され、その数が警告に表示されます。平面波コードにはゴースト原子がなく、書き出すと実在の原子として扱われるためです。分子から読み取る電荷・スピン多重度はこのソースにのみ適用され、CIF の結晶は中性・閉殻として書き出されます。`PERIODIC NONE` または `XY` を選ぶと、対応する `&POISSON`（`PSOLVER MT`）も書き出され、静電相互作用がセルの周期性に一致します。分子に3方向すべて周期的な単位胞の記録（`moleditpy_cell`。Cell Editor、MD System Builder、結果解析プラグインが書き込みます）があれば、真空ボックスではなくその単位胞をそのまま使います。分子が引き伸ばされることはなく、単位胞が分子由来であることが概要に表示されます。スラブの記録は使いません（セルは全方向周期として書き出されるため）。
2. **CIF ファイル**: ディスク上の `.cif` ファイルを読み込み、空間群対称操作を展開。
3. **CIF Viewer パネル**: **CIF Viewer** プラグインで表示中の結晶構造を直接インポート。
4. **手入力の単位胞 (Manual cell)**: 格子の長さと角度を手で入力し、開いている分子をその格子に配置します。直交座標はそのまま保ち単位胞に折り返すので、動くのは周期像だけです。

スーパーセルは100,000原子までです。

スーパーセル展開（$a \times b \times c$）や、**Slab Builder** プラグインで作成したスラブ構造の軸別真空層パディングにも完全対応しています。

-----

## 2. 計算タイプ

`&GLOBAL` の主要な実行タイプをサポートします：

- `ENERGY_FORCE`: 一点エネルギーおよび原子間力の計算
- `GEO_OPT`: 原子座標の幾何構造最適化（`&MOTION` セクションを出力）
- `CELL_OPT`: 格子定数および原子座標の全最適化
- `MD`: ボーン・オッペンハイマー分子動力学法（サーモスタット付き `&MD` セクション）

一点計算時には `&MOTION` セクションが自動的に省略されます。

-----

## 3. DFT と Quickstep の設定

### 基底関数と GTH ポテンシャル

- **MOLOPT 基底関数**: 標準的な Gaussian 基底関数セット（`DZVP-MOLOPT-SR-GTH`, `TZVP-MOLOPT-GTH` など）
- **対応する GTH 擬ポテンシャル**: 選択した交換相関汎関数に応じた Goedecker-Teter-Hutter (GTH) ポテンシャル（`GTH-PBE`, `GTH-BLYP`, `GTH-PADE` など）を元素ごとに自動ペアリング
- **マルチグリッド平面波 (`&MGRID`)**: 電荷密度展開用のカットオフ（`CUTOFF`）および相対カットオフ（`REL_CUTOFF`）
- **Quickstep 精度 (`&QS`)**: 積分スクリーニング閾値 `EPS_DEFAULT`

### 交換相関汎関数と補正

- **対応汎関数**: PBE, BLYP, BP86, PADE (LDA), PBE0, B3LYP。ハイブリッド汎関数の打ち切りクーロン `CUTOFF_RADIUS` は、セルの最短の面間距離の半分を上限とします（斜交セルでは最短の格子ベクトル長の半分では長すぎるため）。
- **ファンデルワールス補正**: Grimme DFT-D2, DFT-D3 zero damping, DFT-D3(BJ) を `&PAIR_POTENTIAL` 経由で設定
- **スピンと電荷**: 開殻系に対する非制限コーン・シャム法（UKS）の自動有効化

-----

## 4. 2つの SCF 戦略

系の電子構造特性に応じて最適な SCF アプローチを選択できます：

1. **軌道変換法 (Orbital Transformation, `&OT`)**:
   - 前処理付き共役勾配法による極めて高効率で安定した直接最小化法
   - 収束が困難な系向けの `&OUTER_SCF` 併用
   - 巨大絶縁体、半導体表面、閉殻分子の計算に最適
2. **従来の対角化法 (Diagonalization)**:
   - フェルミ・ディラック・スメアリング（`&SMEAR`）、仮想軌道追加（`ADDED_MOS`）、および Broyden / DIIS ミキシングによる対角化
   - 小数占有数が生じるため OT 法が適用できない金属系やゼロバンドギャップ系で必須

-----

## 5. 周期境界条件と &KPOINTS

- **Gamma 点計算**: 巨大スーパーセルや孤立分子では `&KPOINTS` セクションを省略し、高速な $\Gamma$ 点アルゴリズムを実行
- **Monkhorst-Pack メッシュ**: 比較的小さな金属・半導体結晶セル向けに明示的な k 点サンプリングを設定
- **逆空間分解能による設定**: 目標とする逆空間サンプリング幅（$\mathrm{\AA}^{-1}$）から自動計算。間隔は $2\pi$ を**含まない**値で指定します（$n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$）。VASP の `KSPACING` や pymatgen は $2\pi$ を含むため、それらの 0.2 はここでの約 0.032 に相当します。

-----

## 利用上の注意

低次元周期性の Poisson solver は `NONE`・`XY` に `MT`、その他の低次元周期性に `ANALYTIC` を使用します。スメアリングには0以外の `ADDED_MOS` が必要です。出力時に静電境界条件と SCF・状態の整合性を確認します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。入力ファイルを保存し（未保存か、保存後に設定を変えた場合だけ保存先を尋ねます）、ファイル名をジョブ名として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 6. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: VASP Input Generator](./Plugin-VASP-Input-Generator-JP) — VASP 入力生成
- [プラグイン: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP) — Quantum ESPRESSO 入力生成
- [プラグイン: Slab Builder](./Plugin-Slab-Builder-JP) — 表面スラブモデル構築
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 結晶構造ビューア

-----

*このページは **CP2K Input Generator v0.14.3** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
