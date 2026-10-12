# プラグイン: Cube File Viewer Advanced

**Cube File Viewer Advanced** は、Gaussian Cube ファイル（`.cube`, `.cub`）の等値面描画に、物理ベースレンダリング（PBR: Physically Based Rendering）、スクリーンスペース環境遮蔽（SSAO）、透過深度ピーリング（Depth Peeling）などの高度なポストプロセスエフェクトを適用する高品質ボリュームビューアです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer_Advanced`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応Python | `>=3.9, <3.15` |
| メニュー位置 | `.cube` / `.cub` ファイル関連付け |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy, PyQt6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 高度なレンダリングパイプライン

標準の Cube File Viewer が軽快な幾何形状描画を重視しているのに対し、Advanced 版は現代的な PyVista / VTK ポストプロセスパイプラインを活用します：
- **スクリーンスペース環境遮蔽 (SSAO)**: 軌道のくぼみ、分子の空隙、重なり合うローブの境界部分に自然な接触影（アンビエントオクルージョン）を生成し、立体的奥行き感を劇的に向上させます。
- **物理ベースレンダリング (PBR)**: 等値面上にリアルな環境光反射、ラフネス（粗さ）、メタリック感を付与。
- **デプスピーリング (Depth Peeling)**: 複数の半透明等値面が重なり合う際に発生する描画順序依存の表示乱れを解消し、奥の骨格やローブを正しく透視描画。
- **トーンマッピング & アンチエイリアス**: 高ダイナミックレンジ（HDR）トーンマッピングと MSAA による滑らかな輪郭表現。

-----

## 2. 調整パラメータ

- **環境遮蔽パラメータ**: SSAO の影響半径（Radius）、バイアス、ブラーの強さをスライダーで微調整可能。
- **マテリアル質感**: 表面のラフネス、光沢強度、メタリック係数を調整。
- **論文品質の画像出力**: SSAO の陰影や PBR の質感をそのまま保持した高解像度レンダリング画像の書き出しに対応。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の高速 Cube ビューア
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 分子構造表示に対する PBR/SSAO レンダリング
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度等値面へのスカラー値マッピング

-----

## 現在の動作とデータの扱い

Cube の読み込みでは、座標の有限性、独立したボクセル軸、原子・データブロックの完全性、宣言されたデータセットを検証します。ファイルは256 MiB、グリッドは2,000,000点までで、不正または過大なデータは拒否されます。単位とグリッド形状は Cube ヘッダーから読み取ります。ビューアーを閉じる、または再読み込みすると、シーンのコールバックと保留中の処理を整理します。

-----

*このページは **Cube File Viewer Advanced v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
