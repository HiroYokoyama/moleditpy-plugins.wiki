# プラグイン: Orbital Comparator

**Orbital Comparator** は、最大4つの Gaussian Cube ファイル（`.cube`, `.cub`）を読み込み、等値、色、不透明度、表示をそれぞれ設定して、MoleditPy の 3D ビューで重ねて比較できるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Orbital_Comparator`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Orbital Comparator` |
| 追加依存関係 | なし（MoleditPy 環境の PySide6, NumPy, PyVista を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Cube を読み込む

最大 4 つの Cube を 1 つの構造に重ねて表示します。`.cube` や `.cub` ファイルをプラグインのウィンドウにドロップするか（複数同時も可）、**Open Files…** か各スロットの **Load…** を使います。各スロットにグリッド、原子数、単位を表示します。**Clear** はスロットを、**Clear All** はすべてを空にします。

**Structure from** で原子を使う Cube を選び、**Load Structure** でその構造を 3D ビューに読み込みます。未保存の構造を置き換える前には確認します。

256 MiB、10,000,000 グリッド点まで読み込めます。軌道やデータが複数あるファイルは、表示するものを選べます。

-----

## 2. スロットの設定

各スロットの設定は、すぐに反映されます。

- **Show**: ローブの表示／非表示。
- **Pos (+)** と **Neg (-)**: ローブの色。既定の色はスロットごとに異なります。
- **Iso** と **Opacity**。**Sync Iso from Cube 1** は、すべてのスロットの等値を Cube 1 に合わせます。
- **Style**（Surface、Wireframe、Points）と **Smooth**。

ほかの操作で 3D シーンが作り直された場合は、**Refresh** でローブを描き直します。

-----

## 3. 使いどころ

- HOMO と LUMO を比べて、重なりと節面を確認する。
- 相互作用するフラグメントの、ドナーとアクセプターの軌道を比べる。
- スピン密度と SOMO を比べる。
- 励起状態の自然遷移軌道や、電子・正孔の密度を比べる。

-----

## 4. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の単一 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 等値面へのスカラー値マッピング
- [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) — Gaussian の出力と `.fchk` からの分子軌道可視化

-----

*このページは **Orbital Comparator v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
