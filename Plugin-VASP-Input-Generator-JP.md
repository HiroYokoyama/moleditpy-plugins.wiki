# プラグイン: VASP Input Generator

**VASP Input Generator** は、分子構造や結晶構造から Vienna Ab initio Simulation Package (VASP) の計算入力ファイル（`POSCAR`, `INCAR`, `KPOINTS`）を直接生成し、リアルタイムプレビューと各種整合性チェックを提供するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_vasp_input_generator`](https://github.com/HiroYokoyama/moleditpy_vasp_input_generator) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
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

主要な計算タイプに応じたプリセットが用意されており、標準的な INCAR パラメータが自動設定されます：

- **一点計算 (Single point)** (`NSW = 0`, `IBRION = -1`)
- **構造緩和 (Ionic relaxation)** (`IBRION = 2`, `ISIF = 2`, 共役勾配法による内部座標緩和)
- **格子＋構造緩和 (Ionic + Cell relaxation)** (`IBRION = 2`, `ISIF = 3`, 内部座標およびセル形状の同時最適化)
- **状態密度 (DOS)** (`ICHARG = 11`, 密な k 点メッシュを用いた静的計算)
- **バンド構造 (Band Structure)** (高対称性パスに沿った非自己無撞着計算)
- **分子動力学 (NVT MD)** (`IBRION = 0`, `MDALGO = 2`, Nosé-Hoover サーモスタット)

### 主要な INCAR 制御項目

- **交換相関汎関数**: PBE, PBEsol, RPBE, LDA (`GGA = PE / PS / RP / --`)。LDA の場合、POTCAR 連結コマンドは PBE ではなく LDA 用のセット（`potpaw_LDA`）を指します。
- **平面波カットオフ (`ENCUT`)**: ユーザー指定または含有元素に基づく自動推奨値
- **収束条件**: 電子状態収束閾値 (`EDIFF`) および原子間力収束閾値 (`EDIFFG`)
- **スメアリング**: ガウス法 (`ISMEAR = 0`), フェルミ・ディラック法 (`ISMEAR = -1`), Methfessel-Paxton 法 (`ISMEAR = 1`), 四面体法 (`ISMEAR = -5`)、および `SIGMA` の設定
- **スピン分極 (`ISPIN = 2`)**: 分子の全電荷およびスピン多重度に応じた初期磁気モーメント（`MAGMOM`）の自動推測
- **ファンデルワールス分散力補正**: DFT-D2 (`IVDW = 1`), DFT-D3 zero damping (`IVDW = 11`), DFT-D3(BJ) (`IVDW = 12`), Tkatchenko-Scheffler (`IVDW = 2`)
- **並列・計算効率設定**: `PREC`, `ALGO`, `LREAL`, `NELM`, `NCORE`
- **カスタム INCAR タグ**: 自由入力テキストエリアにより、任意の追加タグを INCAR の末尾に追記可能

-----

## 4. K 点メッシュの設定

以下のスキームから `KPOINTS` ファイルを自動生成します：

- **逆空間分解能による自動設定**: 逆格子空間の目標サンプリング間隔（$\mathrm{\AA}^{-1}$）を指定して格子定数に応じた $k_a \times k_b \times k_c$ を自動算出。間隔は $2\pi$ を**含まない**値で指定します（$n_i = \lceil |\mathbf{b}_i| / \Delta k \rceil$）。VASP の `KSPACING` や pymatgen は $2\pi$ を含むため、それらの 0.2 はここでの約 0.032 に相当します。
- **Monkhorst-Pack / Gamma-centered メッシュ**: 明示的な分割数と座標シフトの指定
- **Gamma 点のみ**: 単一 $\Gamma$ 点計算（$1 \times 1 \times 1$。巨大スーパーセルや孤立分子向け）
- **スラブ構造の自動認識**: 真空層が追加された非周期軸を検知し、該当する軸の $k$ 点を自動的に 1 に設定

-----

## 5. Selective Dynamics（座標固定）

構造緩和中に特定の原子座標を固定できます：
- 2D または 3D エディタ上で固定したい原子を選択
- **Selective Dynamics** を有効にすると、`POSCAR` のヘッダーおよび座標ブロックに `F F F` が付与され、下層基板を固定した表面緩和などが容易に行えます。

-----

## 6. POTCAR 作成の支援

VASP の擬ポテンシャル（`POTCAR` ファイル）はライセンス契約が必要な有償データであるため、プラグイン自体が擬ポテンシャルを含んだり生成したりすることはありません。

その代わり、構造に含まれる元素を解析し、VASP 推奨の PAW PBE データセットを `POSCAR` の元素順序と完全に一致させて結合するための **コピー可能な `cat` コマンド** を表示します：

```bash
cat /path/to/potcar/PAW_PBE/C/POTCAR \
    /path/to/potcar/PAW_PBE/H/POTCAR \
    /path/to/potcar/PAW_PBE/O/POTCAR > POTCAR
```

-----

## 7. 入力検証と警告表示

計算ミスを防ぐための警告バナーが組み込まれています：
- 孤立分子やスラブにおける真空層の不足（不要な双極子間相互作用の警告）
- 非周期な真空軸に対する過剰な k 点サンプリングの警告
- 巨大スーパーセル中の孤立分子に対する高密度 k 点の警告（計算リソース浪費の防止）
- 半導体・絶縁体に対する不適切なスメアリング設定の警告

-----

## 利用上の注意

DOS 計算は選択したスメアリングを使用します。有効な追加 INCAR タグは生成値を上書きし、実際に適用される `ISMEAR` で検証します。四面体法には適切な k 点メッシュが必要です。追加タグのトップレベル定義は一意で有効なものを指定します。

[Job Manager](./Plugin-Job-Manager-JP) がインストールされていると、Save の隣に **Submit to Cluster...** が表示されます。選んだディレクトリに INCAR、KPOINTS、POSCAR、POTCAR.readme を書き出し（内容が最新なら書き直しません）、4 ファイルをディレクトリ名のジョブ 1 件として Job Manager に渡してダイアログを閉じます。Job Manager がなければボタンは表示されません。

-----

## 8. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP) — 平面波 DFT の代替
- [プラグイン: CP2K Input Generator](./Plugin-CP2K-Input-Generator-JP) — ガウス基底＋平面波（GPW）法 DFT
- [プラグイン: Slab Builder](./Plugin-Slab-Builder-JP) — バルク結晶から表面スラブを切り出し
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 結晶構造の可視化と確認

-----

*このページは **VASP Input Generator v0.12.0** を対象に、2026-12-05 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
