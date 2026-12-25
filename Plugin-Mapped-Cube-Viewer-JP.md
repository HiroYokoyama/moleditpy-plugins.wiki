# プラグイン: Mapped Cube Viewer

**Mapped Cube Viewer** は、第1の Gaussian Cube ファイル（電子密度など）から作った等値面を、第2の Cube ファイル（静電ポテンシャルなど）の値で色分けするプラグインです。ESP マップの図を作れます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Mapped_Cube_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Mapped Cube Viewer` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6, RDKit を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 2 つの Cube ファイルを指定する

**Browse** で 2 つのファイルを選びます。

1. **Surface (Density)**: 形を決める Cube。通常は全電子密度です。
2. **Property (Color)**: その面を色分けする Cube。通常は静電ポテンシャルです。

物性値は面の上に補間します。面は **Surface Isovalue** で決めます。密度の場合は 0.001 か 0.002 a.u. が一般的です。

単位とグリッドの形はヘッダーから読み取ります。原子とフィールドのデータがそろい、座標が有限で、グリッドの軸が独立している必要があります。256 MiB、10,000,000 グリッド点まで対応します。軌道やデータが複数あるファイルは、使うものを選べます。未保存の構造を置き換える前には確認します。

-----

## 2. 配色と書き出し

- **Style** でカラーマップを選びます。jet、rainbow、bwr、seismic、coolwarm、viridis、plasma、magma、inferno と、それぞれの反転版（`_r`）があります。既定は `jet_r` です。
- **Min** と **Max** で色の範囲を固定します（単位は物性値の Cube と同じ）。異なる分子を比べるときに使います。**Fit Range to Surface** は、面上の値に合わせます。
- **Opacity** で面の透明度を設定します。
- **Export View** は 3D ビューを、**Export Color Bar** はカラーバーを PNG で保存します。**Transparent Background** は両方に効きます。

-----

## 3. ESP マップの読み方

既定の `jet_r` では、負のポテンシャルが赤、正が青です。

- 赤い領域は電子が多く、求電子剤の攻撃を受けやすい部分です。青い領域は電子が少ない部分です。
- 水素結合のドナーとアクセプター、芳香環の π 面、ハロゲンの σ ホールも、この図で確認できます。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 単一 Cube ファイルの等値面描画
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR ポストプロセス対応 Cube ビューア
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

*このページは **Mapped Cube Viewer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
