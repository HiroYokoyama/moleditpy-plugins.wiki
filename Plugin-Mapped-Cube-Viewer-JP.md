# プラグイン: Mapped Cube Viewer

**Mapped Cube Viewer** は、第1の Gaussian Cube ファイル（電子密度など）から生成した 3D 等値面上に、第2の Cube ファイル（静電ポテンシャルなど）のスカラー値を補間マッピングし、計算化学で広く用いられる「ESP マップ電子密度曲面（MEP サーフェス）」を生成・可視化するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Mapped_Cube_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `Plugins ▸ Mapped Cube Viewer...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PyQt6, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 2つの Cube ファイルを用いたマッピング手順

分子静電ポテンシャル（MEP: Molecular Electrostatic Potential）曲面を以下の手順で生成します：
1. **形状定義 Cube ファイル (Surface)**: 等値面の幾何構造を決定（通常、ファンデルワールス表面に相当する全電子密度 $\rho = 0.001\ \mathrm{a.u.}$ または $0.002\ \mathrm{a.u.}$ を指定）。
2. **物性値 Cube ファイル (Property)**: 表面上にマッピングするスカラー場（静電ポテンシャル $V(\mathbf{r})$ など）を指定。
3. **3次元空間補間**: 三角形メッシュ化された等値面の各頂点において、第2の Cube データのスカラー値を3重線形補間（Trilinear interpolation）し、指定したカラーマップで着色します。

-----

## 2. カラーマップとレンジ設定

- **多彩なカラーマップ**: 定番の Rainbow / Jet、Coolwarm、赤-白-青（Red-White-Blue）、Viridis、Plasma、Spectral などに対応。
- **対称レンジ固定**: カラーバーの最小値と最大値（例: $[-0.05, +0.05]\ \mathrm{a.u.}$、または $[-30, +30]\ \mathrm{kcal/mol}$）を数値入力で固定でき、異なる分子間でのポテンシャル比較を正確に行えます。
- **インタラクティブカラーバー**: 数値目盛り付きのカラーバーを 3D 画面上に重畳表示。

-----

## 3. 化学的応用

- **求電子・求核攻撃部位の特定**: 負のポテンシャル領域（赤色）は電子豊富で求電子試薬の攻撃を受けやすい部位を示し、正の領域（青色）は求核攻撃を受けやすい部位を示します。
- **水素結合能の視覚化**: 分子表面における水素結合ドナー（$+$）とアクセプター（$-$）の局在を一目で把握。
- **芳香環の $\pi$ 電子雲やハロゲン結合**: ベンゼン環の $\pi$ 電子面（負の電位）や、ハロゲン原子先端の $\sigma$ ホール（正の電位）の観察に最適です。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 単一 Cube ファイルの等値面描画
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR ポストプロセス対応 Cube ビューア
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

## 現在の動作とデータの扱い

Cube の読み込みでは、座標の有限性、独立したボクセル軸、原子・データブロックの完全性、宣言されたデータセットを検証します。ファイルは256 MiB、グリッドは2,000,000点までで、不正または過大なデータは拒否されます。単位とグリッド形状は Cube ヘッダーから読み取ります。ビューアーを閉じる、または再読み込みすると、シーンのコールバックと保留中の処理を整理します。

-----

*このページは **Mapped Cube Viewer v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
