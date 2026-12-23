# プラグイン: Cube File Viewer

**Cube File Viewer** は、Gaussian Cube 形式（`.cube`, `.cub`）の 3D スカラー空間グリッドデータを読み込み、分子軌道、電子密度、静電ポテンシャル、スピン密度などの等値面（アイソサーフェス）を MoleditPy の 3D ビューア内に直接レンダリングするプラグインです。

> [!WARNING]
> **v2026.10.31 以前をお使いの方は v2026.12.24 へ更新してください。** 軌道が複数入ったファイルでは、何も知らせずに常に最初の軌道を表示していました。該当する図を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.cube` / `.cub` ファイル関連付け（ドラッグ＆ドロップまたは `File ▸ Open`） |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Cube ファイルの読み込み

- **自動ファイル関連付け**: `.cube` および `.cub` の拡張子ハンドラーとして登録されているため、メニューの `File ▸ Open` やウィンドウへのドラッグ＆ドロップ操作で即座に等値面が展開されます。
- **分子構造の同時展開**: Cube ファイルのヘッダーに記述されている原子番号および直交座標を自動的にパースし、分子骨格（原子・結合）と 3D ボリュームデータを同時に描画します。
- **多彩な空間データに対応**: 符号付き分子軌道波動関数（$\pm\psi$）、全電子密度（$\rho$）、静電ポテンシャル（ESP）、スピン密度（$\rho_\alpha - \rho_\beta$）を的確に扱えます。

-----

## 2. 等値面（アイソサーフェス）の制御

- **正負の位相表示**: 分子軌道などの符号付きデータでは、正の位相（青色）と負の位相（赤色／橙色）の等値面を同時に描画。
- **アイソバリュー（閾値）の調整**: スライダー操作により、等値面の閾値をリアルタイムに変更可能。
- **透明度とマテリアル設定**: 等値面の不透明度（オパシティ）を調整し、軌道内部の分子骨格を透かして見ることができます。
- **表示スタイルの切り替え**: ソリッド曲面（Solid）、ワイヤーフレームメッシュ（Wireframe）、点群（Points）を柔軟に切り替え可能。

-----

## 利用上の注意

Cube ファイルは256 MiB、10,000,000グリッド点まで対応します。単位とグリッド形状はヘッダーから読み取ります。読み込みには完全な原子・フィールドデータ、有限の座標、独立したグリッド軸が必要です。軌道やデータが複数あるファイルでは、表示するものを選べます。未保存の構造を置き換える前には確認します（2026.12.24）。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR 質感と環境遮蔽を備えた高品質 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度曲面への ESP カラースカラーマッピング
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

*このページは **Cube File Viewer v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
