# プラグイン: VASP Input Generator

**VASP Input Generator** は、分子構造や結晶構造から Vienna Ab initio Simulation Package (VASP) の計算入力ファイル（`POSCAR`, `INCAR`, `KPOINTS`）を直接生成し、リアルタイムプレビューと各種整合性チェックを提供するプラグインです。

> [!WARNING]
> **v0.14.1 以前をお使いの方は v0.14.2 へ更新してください。** 以前のバージョンでは、次の場合にエラーなしで誤った入力が書き出されることがありました。
> - **ダイアログを開いたまま分子を変更した場合**（3D ビューで原子を動かすなど）に、変更前の構造が書き出されていました。
> - **電荷の自動設定**: スーパーセルに 1 個分の電荷しか付かない、または 3D 表示後に電荷が 0 になっていました。
> - **CIF ファイル**: 磁気構造の CIF は非対称単位だけが読まれ、元素記号の列がない `HO1` や `CD1` というラベルはホルミウムやカドミウムと読まれ、読めない行は無視されていました。
> - **3D ビューに表示した結晶**が、ダイアログを開き直すと真空箱の中のクラスターとして扱われていました。
> - **基本単位格子への変換**で、最大 0.1 Å の実際の歪みが消えていました。
> - **Workflow**: 収束しなかったステップの結果が次に使われ、再実行すると前回の構造が使われていました。
> - **HSE06 と D3 補正**の組み合わせで減衰パラメータが書かれず（VASP 5.4.4 は黙って PBE の値を使います）、dimer の初期方向が質量で割られていませんでした。
> 
> 該当する入力は作り直してください。
>
> 0.14.1 より前のバージョンは、ICSD の CIF ファイルをエラーなしで誤って読み込んでいました。ICSD は 0 を `.` と書くため、そのサイトが捨てられ、原点や座標面上の原子がすべて消えていました（KMnF3 が K 1 個になる）。また、`Wat` というラベルのサイトが酸素ではなくタングステンとして読まれていました。古いバージョンで ICSD の CIF から入力を作った場合は、0.14.1 以降で CIF を読み直して入力を作り直してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_vasp_input_generator`](https://github.com/HiroYokoyama/moleditpy_vasp_input_generator) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `File ▸ Export ▸ VASP Input (POSCAR/INCAR)...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 構造の入力元

本プラグインは4通りの幾何構造入力をサポートしています：

1. **現在の分子 (Current Molecule)**: MoleditPy のエディタで現在開いている分子。ユーザー指定または自動マージンによる直交真空ボックスに配置されます。ゴースト原子・ダミー原子（NICS プローブの `Bq`・`H:`、`*`）は除外され、その数が警告に表示されます。平面波コードにはゴースト原子がなく、書き出すと実在の原子として扱われるためです。分子に3方向すべて周期的な単位胞の記録（`moleditpy_cell`。Cell Editor、MD System Builder、結果解析プラグインが書き込みます）があれば、真空ボックスではなくその単位胞をそのまま使います。分子が引き伸ばされることはなく、単位胞が分子由来であることが概要に表示されます。スラブの記録は使いません（セルは全方向周期として書き出されるため）。
2. **CIF ファイル**: ディスク上の `.cif` ファイルを直接読み込み。CIF 内に定義された空間群対称操作を用いて非対称単位から完全な単位格子を展開します。
3. **CIF Viewer パネル**: MoleditPy の CIF Viewer プラグインで現在表示されている構造を、ファイルを再読み込みすることなく直接コピーします。
4. **手入力の単位胞 (Manual cell)**: 格子の長さと角度を手で入力し、開いている分子をその格子に配置します。直交座標はそのまま保ち単位胞に折り返すので、動くのは周期像だけです。

スーパーセルは100,000原子までです。

表面やスラブモデルの構築には、姉妹プラグインの **Slab Builder** を使用して CIF を出力し、それをそのまま読み込ませることができます。

-----

## 2. スーパーセルと真空層の制御

- **スーパーセル展開**: 格子ベクトルに沿って独立した整数倍率（$a \times b \times c$）を指定して単位格子を拡張可能。
- **軸別の真空層パディング**: 全方向均一な直交ボックスだけでなく、特定の軸のみに真空層を追加可能（例: $a$ と $b$ に周期境界条件を維持したまま $c$ 軸方向にのみ真空を設けるスラブ計算）。
- **Direct / Cartesian 座標**: POSCAR 生成時の座標系として Direct（分数座標）と Cartesian（直交座標）を切り替え可能。

-----

## 3. 計算プリセットと INCAR 設定

主要な計算タイプに応じたプリセットが用意されており、標準的な INCAR パラメータが自動設定されます。各タグは VASP 6.5.1 で実際に走った入力と照合済みです。

- **一点計算 (Single point)** (`NSW = 0`, `IBRION = -1`)
- **構造緩和 (Ionic relaxation)** (`IBRION = 2`, `ISIF = 2`)
- **格子＋構造緩和 (Ionic + Cell relaxation)** (`IBRION = 2`, `ISIF = 3`)
- **状態密度 (DOS)** (`LORBIT = 11`, `NEDOS = 3001`。単独では自己無撞着計算。ワークフローの DOS ステップは SCF の CHGCAR を `ICHARG = 11` で読みます)
- **バンド構造 (Band Structure)** (`ICHARG = 11` とラインモードのパス。ハイブリッド汎関数では密度を固定できないため、ゼロ重み k 点を加えた自己無撞着計算)
- **分子動力学 (NVT)** (`IBRION = 0`, `MDALGO = 2`, Nosé-Hoover サーモスタット, `ISYM = 0`)
- **分子動力学 (NVE)** (`MDALGO = 1`, `ANDERSEN_PROB = 0`)
- **分子動力学 (NPT)** (原子と格子の Langevin 熱浴: `MDALGO = 3`, `ISIF = 3`, 元素ごとの `LANGEVIN_GAMMA`, `LANGEVIN_GAMMA_L`, `PMASS`, `PSTRESS`)
- **フォノン（有限差分）** (`IBRION = 5`, `POTIM = 0.015`, `NFREE = 2`, `EDIFF` 1E-8) と **フォノン＋誘電率（DFPT）** (`IBRION = 8`, `LEPSILON`, `LREAL = .FALSE.`)。いずれもセルの Γ 点モード
- **光学特性** (`LOPTICS`, `CSHIFT = 0.1`, `NEDOS = 2000`。`NBANDS` は追加タグで増やします)
- **遷移状態（improved dimer）** (`IBRION = 44`) と **反応経路（IRC）** (`IBRION = 40`)、いずれも `ISYM = 0`。初期方向は POSCAR の速度ブロックとして書き、**モードソース**から取ります：終点構造（POSCAR・CONTCAR・CIF。最近接イメージを通した終点−始点）か、振動計算の OUTCAR の最大の虚数モード（原子は位置で対応付け）。
- **NEB（nudged elastic band）** (`IMAGES`, `SPRING = -5`, `IBRION = 1`。VTST タグなし)：セルと終点構造の間をイメージで補間します（7 節）。

### 主要な INCAR 制御項目

- **交換相関汎関数**: PBE, PBEsol, RPBE, LDA (`GGA = PE / PS / RP / CA`。LDA の POTCAR コマンドは `potpaw_LDA` を指します)、ハイブリッドの HSE06 (`LHFCALC`, `HFSCREEN = 0.2`) と PBE0（いずれも `ALGO = Damped`, `TIME = 0.4`）、メタ GGA の SCAN と r2SCAN (`METAGGA`, `LASPH`)
- **平面波カットオフ (`ENCUT`)**: ユーザー指定。POTCAR ライブラリがあれば最大の ENMAX（可変セル計算では 1.3 × ENMAX）と照合します
- **収束条件**: 電子状態収束閾値 (`EDIFF`) および原子間力収束閾値 (`EDIFFG`)
- **スメアリング**: ガウス法 (`ISMEAR = 0`), フェルミ・ディラック法 (`ISMEAR = -1`), Methfessel-Paxton 法 (`ISMEAR = 1`), 四面体法 (`ISMEAR = -5`)、および `SIGMA` の設定
- **スピン**: なし、コリニア (`ISPIN = 2`)、ノンコリニア (`LNONCOLLINEAR`)、スピン軌道相互作用 (`LSORBIT`)。ノンコリニアの 2 モードは `GGA_COMPAT = .FALSE.` と原子あたり 3 成分の MAGMOM を書き、`vasp_ncl` が必要です。初期磁気モーメントは元素ごとに入力でき（`Fe=3 O=0`）、未指定の元素は推定値（d 金属 5 µB、それ以外 0.6）または 0 になります
- **ファンデルワールス分散力補正**: DFT-D2 (`IVDW = 1`), DFT-D3 zero damping (`IVDW = 11`), DFT-D3(BJ) (`IVDW = 12`), Tkatchenko-Scheffler (`IVDW = 2`)
- **並列・計算効率設定**: `PREC`, `ALGO`, `LREAL`, `NELM`, `NCORE`
- **カスタム INCAR タグ**: 自由入力テキストエリアにより、任意の追加タグを INCAR の末尾に追記可能

### Corrections タブ

- **DFT+U**（Dudarev, `LDAUTYPE = 2`）：元素ごとの有効 U（`Fe=4.0`）。殻は元素で決まり（ランタノイド・アクチノイドは f、遷移金属は d、それ以外は p）、U のない元素は `LDAUL = -1`。`LMAXMIX` を 4（d）または 6（f）に上げます。CHGCAR を読むバンド計算とノンコリニア計算でも同様です。
- **双極子補正**：c 方向のスラブ（`IDIPOL = 3`）か箱の中の分子（`IDIPOL = 4`）。`LDIPOL` と、原子の中心（周期軸ごとに円周平均するので c = 0 をまたぐスラブも正しく扱えます）を `DIPOL` に書きます。
- **電荷**：分子の形式電荷、または入力値。POTCAR ライブラリがあれば `NELECT`（価電子数 − 電荷）を書きます。

-----

## 4. K 点メッシュの設定

以下のスキームから `KPOINTS` ファイルを自動生成します：

- **逆空間分解能による自動設定**: 逆格子空間の目標サンプリング間隔（$\mathrm{\AA}^{-1}$）を指定して格子定数に応じた $k_a \times k_b \times k_c$ を自動算出。間隔は $2\pi$ を**含まない**値で指定します（$n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$）。VASP の `KSPACING` や pymatgen は $2\pi$ を含むため、それらの 0.2 はここでの約 0.032 に相当します。
- **Monkhorst-Pack / Gamma-centered メッシュ**: 明示的な分割数と座標シフトの指定
- **Gamma 点のみ**: 単一 $\Gamma$ 点計算（$1 \times 1 \times 1$。巨大スーパーセルや孤立分子向け）
- **ラインモードのバンドパス**: セルから選ぶ Setyawan-Curtarolo の高対称パス（立方・fcc・bcc・六方・正方・直方、スラブは 2 次元パス。それ以外は汎用パスと明示）、角にラベル付き。バンドタスクで自動選択されます
- **メッシュ＋ゼロ重みパス**: ハイブリッドのバンド構造用。SCF メッシュを明示リスト（k と −k を対にする）で書き、その後にパスを重み 0 で続けます
- **スラブ構造の自動認識**: 真空層が追加された非周期軸を検知し、該当する軸の $k$ 点を自動的に 1 に設定

-----

## 5. Selective Dynamics（座標固定）

構造緩和中に特定の原子座標を固定できます：
- 2D または 3D エディタ上で固定したい原子を選択
- **Selective Dynamics** を有効にすると、`POSCAR` のヘッダーおよび座標ブロックに `F F F` が付与され、下層基板を固定した表面緩和などが容易に行えます。

-----

## 6. POTCAR

VASP の擬ポテンシャル（`POTCAR` ファイル）はライセンス契約が必要なデータのため、プラグインには含まれていません。

**自分のライブラリを使う場合**: 擬ポテンシャルのフォルダ（`<名前>/POTCAR`、またはその中の `potpaw_PBE.64` / `potpaw_LDA.64` セット。汎関数に合わせて選択）を指定すると、POSCAR の順に POTCAR を組み立ててバイト単位でコピーし、`POTCAR.readme` に各 TITEL と ENMAX・ZVAL を記録します。ENCUT を ENMAX と照合し、電荷のあるセルには NELECT を書きます。見つからない擬ポテンシャルがあれば部分的な POTCAR は書かず、警告にその名前を出します。

**ライブラリがない場合**は、VASP 推奨の PAW データセットを `POSCAR` の元素順に結合する **コピー可能な `cat` コマンド** を書き出します：

```bash
cat "$VASP_PP_PATH/potpaw_PBE/C/POTCAR" \
    "$VASP_PP_PATH/potpaw_PBE/H/POTCAR" \
    "$VASP_PP_PATH/potpaw_PBE/O/POTCAR" > POTCAR
```

**0.14.2 での変更**: データセット名が VASP の現在の推奨（`Fe_pv`, `Co_pv`, `Ni_pv`, `Cu_pv`, `Mg_pv`, `Be_sv`, `Re_pv`, `Os_pv`、`Pr_3`〜`Lu_3`）に変わり、DFT+U・ハイブリッド・非共線の計算では `LASPH = .TRUE.` を書くようになりました。以前のバージョンで作った計算とは全エネルギーを比較できません。1 つの研究の中では、同じバージョンか同じデータセット名を使ってください。

-----

## 7. ワークフローと NEB

**Workflow** タブでは、任意の構造緩和・SCF・バンド構造・DOS をつなげられます。Save すると `run_vasp.sh` と、ステップごとの INCAR・KPOINTS（`INCAR.scf`、`KPOINTS.bands` など）を POSCAR・POTCAR と同じ階層に書き出します。スクリプトは各ステップを専用のディレクトリ（`01_relax`、`02_scf`、`03_bands`、`04_dos`）で実行します：

- 緩和後の CONTCAR を以降の全ステップの POSCAR にし、緩和が収束しなければ停止します
- バンドと DOS は SCF の CHGCAR を読みます（`ICHARG = 11`）。DOS は密なメッシュと四面体法を使い、SCF は読み手に必要な `LMAXMIX` で CHGCAR を書きます
- ハイブリッド汎関数では、バンドと DOS は自己無撞着計算になり、バンド計算の KPOINTS は SCF の IBZKPT とゼロ重みパスから作り直されます
- `vasp_gam`・`vasp_std`・`vasp_ncl` をステップごとに選びます（`VASP_STD`・`VASP_GAM`・`VASP_NCL` で上書き可）。MPI 数は `NP`、スケジューラ、タブの既定値の順に決まります

**NEB** タスクはセルと終点構造の間のイメージを補間し、`POSCAR.00` … と、`00` … `N+1` フォルダを作るスクリプトを書き出します。スクリプトは MPI 数が `IMAGES` の倍数かを確認し、親ディレクトリから VASP を 1 回実行します。

各ステップの出力は VASP の標準名のままフォルダに残り、[VASP Result Analyzer](./Plugin-VASP-Result-Analyzer-JP) でそのまま読めます。

-----

## 8. 入力検証と警告表示

計算ミスを防ぐための警告バナーが組み込まれています：
- 孤立分子やスラブにおける真空層の不足（不要な双極子間相互作用の警告）
- 非周期な真空軸に対する過剰な k 点サンプリングの警告
- 巨大スーパーセル中の孤立分子に対する高密度 k 点の警告（計算リソース浪費の防止）
- 半導体・絶縁体に対する不適切なスメアリング設定の警告
- POTCAR の ENMAX を下回る ENCUT、NELECT のない荷電セル、ゼロ重み k 点のないハイブリッドのバンド計算、分子やスラブでの NPT、追加バンドのない LOPTICS、初期方向のない dimer・IRC

-----

## 利用上の注意

DOS 計算は選択したスメアリングを使用します。有効な追加 INCAR タグは生成値を上書きし、実際に適用される `ISMEAR` で検証します。四面体法には適切な k 点メッシュが必要です。追加タグのトップレベル定義は一意で有効なものを指定します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。選んだディレクトリにファイルを書き出し（内容が最新なら書き直しません）、ディレクトリ名のジョブ 1 件として Job Manager に渡してダイアログを閉じます。単発計算は INCAR が先頭、ワークフローと NEB は `run_vasp.sh` が先頭なので、Job Manager は Bash スクリプトとして実行します。Job Manager がなければボタンは表示されません。

-----

## 9. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP) — 平面波 DFT の代替
- [プラグイン: CP2K Input Generator](./Plugin-CP2K-Input-Generator-JP) — ガウス基底＋平面波（GPW）法 DFT
- [プラグイン: Slab Builder](./Plugin-Slab-Builder-JP) — バルク結晶から表面スラブを切り出し
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 結晶構造の可視化と確認
- [プラグイン: VASP Result Analyzer](./Plugin-VASP-Result-Analyzer-JP) — 出力の読み込み

-----

*このページは **VASP Input Generator v0.14.2** を対象に、2026-12-23 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
