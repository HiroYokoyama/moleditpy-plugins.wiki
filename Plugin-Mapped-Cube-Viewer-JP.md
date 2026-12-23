# プラグイン: Mapped Cube Viewer

**Mapped Cube Viewer** は、第1の Gaussian Cube ファイル（電子密度など）から生成した 3D 等値面上に、第2の Cube ファイル（静電ポテンシャルなど）のスカラー値を補間マッピングし、計算化学で広く用いられる「ESP マップ電子密度曲面（MEP サーフェス）」を生成・可視化するプラグインです。

> [!WARNING]
> **v2026.10.31 以前をお使いの方は v2026.12.24 へ更新してください。** 分子や位置が異なる 2 つの cube をメッセージなしで受け付けていました。軌道が複数入ったファイルでは、常に最初の軌道を表示していました。該当する図を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Mapped_Cube_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Mapped Cube Viewer...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6, RDKit を使用） |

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

## 利用上の注意

Cube ファイルは256 MiB、10,000,000グリッド点まで対応します。単位とグリッド形状はヘッダーから読み取ります。読み込みには完全な原子・フィールドデータ、有限の座標、独立したグリッド軸が必要です。軌道やデータが複数あるファイルでは、表示するものを選べます。未保存の構造を置き換える前には確認します（2026.12.24）。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 単一 Cube ファイルの等値面描画
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR ポストプロセス対応 Cube ビューア
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

*このページは **Mapped Cube Viewer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
