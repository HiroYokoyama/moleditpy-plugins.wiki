# プラグイン: Cube File Viewer

**Cube File Viewer** は、Gaussian Cube 形式（`.cube`, `.cub`）の 3D スカラー空間グリッドデータを読み込み、分子軌道、電子密度、静電ポテンシャル、スピン密度などの等値面（アイソサーフェス）を MoleditPy の 3D ビューア内に直接レンダリングするプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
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

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer Advanced](./Plugin-Cube-File-Viewer-Advanced-JP) — PBR 質感と環境遮蔽を備えた高品質 Cube ビューア
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度曲面への ESP カラースカラーマッピング
- [プラグイン: Orbital Comparator](./Plugin-Orbital-Comparator-JP) — 複数 Cube ファイルの並列比較

-----

## 現在の動作とデータの扱い

Cube の読み込みでは、座標の有限性、独立したボクセル軸、原子・データブロックの完全性、宣言されたデータセットを検証します。ファイルは256 MiB、グリッドは2,000,000点までで、不正または過大なデータは拒否されます。単位とグリッド形状は Cube ヘッダーから読み取ります。ビューアーを閉じる、または再読み込みすると、シーンのコールバックと保留中の処理を整理します。

-----

*このページは **Cube File Viewer v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
