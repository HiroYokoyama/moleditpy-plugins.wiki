# プラグイン: Cube File Viewer Advanced

**Cube File Viewer Advanced** は、Gaussian Cube ファイル（`.cube`, `.cub`）の等値面描画に、物理ベースレンダリング（PBR: Physically Based Rendering）、スクリーンスペース環境遮蔽（SSAO）、透過深度ピーリング（Depth Peeling）などの高度なポストプロセスエフェクトを適用する高品質ボリュームビューアです。

> [!WARNING]
> **v2026.11.21 以前をお使いの方は v2026.12.24 へ更新してください。** 軌道が複数入ったファイルでは、何も知らせずに常に最初の軌道を表示していました。該当する図を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer_Advanced`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.cube` / `.cub` ファイル関連付け |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy, PySide6 を使用） |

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

## 利用上の注意

Cube ファイルは256 MiB、10,000,000グリッド点まで対応します。単位とグリッド形状はヘッダーから読み取ります。読み込みには完全な原子・フィールドデータ、有限の座標、独立したグリッド軸が必要です。軌道やデータが複数あるファイルでは、表示するものを選べます。未保存の構造を置き換える前には確認します（2026.12.24）。
新しい cube を開くと、開いているビューアは閉じられます。別のプラグインやスクリプト（MCP Server 経由など）から開いた場合も同様なので、前のビューアが新しいビューアの等値面を消すことはなくなりました。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の高速 Cube ビューア
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 分子構造表示に対する PBR/SSAO レンダリング
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度等値面へのスカラー値マッピング

-----

*このページは **Cube File Viewer Advanced v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
