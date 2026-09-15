# プラグイン: NICS Placer

**NICS Placer** は、3次元分子構造内の環構造を自動検出し、核独立化学シフト（NICS: Nucleus-Independent Chemical Shift）のゴースト原子プローブ（`Bq`）を最適位置に配置するプラグインです。標準的な NICS(0) / NICS(1)± の配置だけでなく、空間的な磁気遮蔽マップを作成するための 2D・3D プローブグリッド配置にも対応しています。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_nics_placer`](https://github.com/HiroYokoyama/moleditpy_nics_placer) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `3D Edit ▸ NICS Placer...` および `3D Edit ▸ NICS Grid (2D, 3D)...` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 概要とプローブ配置モード

NICS は、分子内の仮想ゴースト原子位置における磁気遮蔽テンソルを量子化学計算（NMR）によって求めることで芳香属性・反芳香属性を評価する指標です。本プラグインは2つの配置モードを提供します：

### 環プローブモード (`3D Edit ▸ NICS Placer...`)
- **NICS(0)**: 環を構成する原子の幾何中心（重心）の環平面上にゴーストプローブを配置します。
- **NICS(1)±**: 環の主平面に対して特異値分解（SVD）による最適平面を求め、その法線方向に沿って上下に配置します。
- **プローブ高さの調整**: 既定の $1.0\ \mathrm{\AA}$ から任意の値（$0.5\ \mathrm{\AA}$, $1.5\ \mathrm{\AA}$, $2.0\ \mathrm{\AA}$ など）へ自由に変更可能。湾曲した大環状分子や立体障害のある置換基を避ける微調整にも有用です。

### グリッドプローブモード (`3D Edit ▸ NICS Grid (2D, 3D)...`)
- **1D / 2D 平面グリッド**: 分子平面を含む指定矩形領域に均等間隔の 2D プローブグリッドを展開し、2次元 NICS 等高線図の元データを生成します。
- **3D 空間ボックス**: 3次元空間にグリッドボックスを生成し、Iso-Chemical Shielding Surfaces（ICSS: 等化学遮蔽曲面）のデータを作成します。

-----

## 2. 環認識と面の整合性

- **自動環認識**: RDKit の SSSR（最小環セット）を用いて、5員環・6員環をはじめとする芳香族・反芳香族・非芳香族の各環を自動検出します。
- **法線ベクトルの向きの統一**: ナフタレンやポルフィリンなどの縮合環・多環系において、「NICS(1) 上面」が分子全体で同一の面側を向くように、分子全体の参照軸に基づいて法線方向を自動整合します。
- **平面性（Planarity）の評価**: 環構成原子の SVD 平面からの二乗平均平方根偏差（RMSD）を算出し、非平面性が高く（$\Delta > 0.1\ \mathrm{\AA}$）法線方向の定義が曖昧になりやすい環には警告バッジを表示します。

-----

## 3. 3D ビューアでのインタラクティブプレビュー

3D ビューア上にプローブ球が色分け表示され、視覚的に確認できます：
- **緑色球**: 有効化されており、分子構造に確定登録されるプローブ位置
- **灰色球**: 候補として計算されたが無効化されているプローブ
- **選択の操作**: 3D ビューア上の球をクリックするか、ダイアログ内のテーブルのチェックボックスを切り替えることで、個々のプローブの採用・除外を柔軟に切り替えられます。

-----

## 4. DFT 入力生成プラグインとの連携

配置されたプローブ原子はゴースト原子属性（`custom_symbol = "Bq"`）を持ちます。
- **ORCA Input Generator Pro**: 入力ファイル生成時に自動的に `Bq` 元素として座標ブロックに書き込まれ、`! NMR` キーワードを用いた ORCA ジョブの準備が完了します。
- **Gaussian Input Generator Pro**: 同様に `Bq` ゴースト原子として `%oldchk` や NMR 計算ブロックに出力されます。

-----

## 5. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: ORCA NICS Analyzer](./Plugin-ORCA-NICS-Analyzer-JP) — ORCA の NMR 出力から NICS 曲線・2Dマップ・3D ICSS を解析・可視化
- [プラグイン: ORCA Input Generator Pro](./Plugin-ORCA-Input-Generator-Pro-JP) — Bq プローブを含む ORCA NMR 入力作成
- [プラグイン: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) — Gaussian NMR 入力作成

-----

*このページは **NICS Placer v2.3.0** を対象に、2026-09-16 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
