# プラグイン: Cube File Viewer

**Cube File Viewer** は、Gaussian Cube 形式（`.cube`, `.cub`）の 3D スカラー空間グリッドデータを読み込み、分子軌道、電子密度、静電ポテンシャル、スピン密度などの等値面を MoleditPy の 3D ビューに描くプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.cube` / `.cub` ファイル（ドラッグ＆ドロップまたは `File ▸ Import`）+ `Plugin ▸ Cube File Viewer` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Cube ファイルを開く

`.cube` や `.cub` のファイルは、ウィンドウにドロップするか、`File ▸ Import` から開きます。`Plugin` メニューからプラグインを選んで開くこともできます。ヘッダーにある原子を、等値面と一緒に表示します。分子軌道、電子密度、静電ポテンシャル、スピン密度に使えます。

単位とグリッドの形はヘッダーから読み取ります。原子とフィールドのデータがそろい、座標が有限で、グリッドの軸が独立している必要があります。256 MiB、10,000,000 グリッド点まで対応します。軌道やデータが複数あるファイルは、**Data set** で選びます。未保存の構造を置き換える前には確認します。

-----

## 2. 等値面の調整

- 正と負の等値面を描きます。既定の色は正が青、負が赤です。**Pos Color** と **Neg Color** で変えられます。**Use complementary color for neg** をオンにすると、負の色を正の色の補色にします。
- **Isovalue** は、数値欄かスライダーで変えます。
- **Opacity** を下げると、面の内側の分子が見えます。
- **Style** は Surface、Smoothed Surface、Wireframe、Points です。**Smooth Shading** はオフにできます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR 質感と環境遮蔽を備えた高品質 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度曲面への ESP カラースカラーマッピング
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

*このページは **Cube File Viewer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
