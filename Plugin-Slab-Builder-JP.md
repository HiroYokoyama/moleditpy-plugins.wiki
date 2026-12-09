# プラグイン: Slab Builder

**Slab Builder** は、3次元バルク結晶構造から任意の $(hkl)$ ミラー指数に沿って表面スラブを切り出し、標準的な P1 CIF ファイルとして書き出すプラグインです。切り出されたスラブは、VASP, Quantum ESPRESSO, CP2K などの周期境界 DFT 入力生成プラグインへそのまま渡すことができます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_slab_builder`](https://github.com/HiroYokoyama/moleditpy_slab_builder) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Structure ▸ Slab Builder...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. バルク結晶の入力元

以下の2系統からバルク結晶構造を取り込みます：

1. **CIF ファイル**: ディスク上の `.cif` ファイルを読み込み、空間群対称操作を展開して単位格子を構築します。
2. **CIF Viewer パネル**: **CIF Viewer** プラグインで現在開いている結晶構造を直接読み込みます。

-----

## 2. 表面方位の指定（ミラー指数）

- **任意の $(hkl)$ 面**: 整数トリプレット $(h, k, l)$ を指定すると、格子ベクトル $\mathbf{a}$ と $\mathbf{b}$ が表面平面内に収まり、$\mathbf{c}$ が積層方向（表面法線方向）を向くように表面基底ベクトルを自動構築します。
- **六方晶ミラー・ブラベ指数**: 4指数表記 $(hkil)$ の入力にも対応しており、余剰指数 $i = -(h + k)$ を自動処理して標準的な $(hkl)$ に変換します。

-----

## 3. スラブの厚み・末端面・真空層

- **積層層数**: 表面ユニットセルの繰り返し数を設定し、スラブの物理的な厚みを制御します。
- **原子数を一定に保つ末端シフト**: 切り出しウィンドウを表面法線に沿ってバルク格子内でスライドさせ、露出する表面末端原子を走査できます。ウィンドウの厚みは厳密に一定に保たれるため、末端位置を変更してもスラブ全体の総原子数は一切変動しません。
- **対称真空層パディング**: 表面法線方向に真空領域を追加します。真空は上面と下面に等しく二分して配分され、スラブは周期境界セルの中心に自動配置されます。
- **直交法線アライメント**: 既定では、$\mathbf{c}$ 軸を表面平面に対して厳密に直交（$\alpha = \beta = 90^\circ$）するように再配向し、効率的な平面波 DFT 計算が可能な直交真空ギャップを生成します。$\mathbf{c}$ 軸を直交化すると上層が横にずれるため、その原子は $\mathbf{a}$/$\mathbf{b}$ 面の内側に折り返されます。

-----

## 4. スーパーセル展開とエクスポート

- **面内スーパーセル**: スラブ格子を整数倍（$n_a \times n_b \times n_c$）して面内を拡張し、吸着分子の配置や格子欠陥、表面再構成のモデルを作成可能。
- **P1 CIF 出力**: 生成されたスラブを P1 CIF ファイルとして保存、またはクリップボードにコピーできます。出力された幾何構造は、MoleditPy の各種周期境界 DFT 入力ジェネレーター（**VASP**, **Quantum ESPRESSO**, **CP2K**）に完全な互換性をもって直接読み込めます。

-----

## 利用上の注意

スラブを作成した後にスーパーセルの繰り返しを適用します。Miller 指数は整数、層数は正数、真空幅と終端シフトは有限値を指定します。終端プレビューは現在の設定を反映します。スーパーセルは100,000原子まで対応します（周期系共通の上限で、1回だけ確認します）。スーパーセルのプレビューを次の構築の元にすることはないので、繰り返し数を変えても展開済みのセルがさらに増えることはありません。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: CIF Viewer](./Plugin-CIF-Viewer-JP) — 結晶構造ビューア
- [プラグイン: VASP Input Generator](./Plugin-VASP-Input-Generator-JP) — 表面スラブの VASP 入力生成
- [プラグイン: Quantum ESPRESSO Input Generator](./Plugin-Quantum-ESPRESSO-Input-Generator-JP) — 表面スラブの pw.x 入力生成
- [プラグイン: CP2K Input Generator](./Plugin-CP2K-Input-Generator-JP) — 表面スラブの Quickstep 入力生成

-----

*このページは **Slab Builder v0.10.0** を対象に、2026-12-09 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
