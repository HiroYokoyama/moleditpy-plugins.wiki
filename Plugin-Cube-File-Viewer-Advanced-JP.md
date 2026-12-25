# プラグイン: Cube File Viewer Advanced

**Cube File Viewer Advanced** は、Gaussian Cube ファイル（`.cube`, `.cub`）の等値面に、物理ベースレンダリング（PBR）、スクリーンスペース環境遮蔽（SSAO）、半透明面の深度ピーリングなどの描画効果を加えるビューアです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Cube_File_Viewer_Advanced`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `.cube` / `.cub` ファイル（ドラッグ＆ドロップまたは `File ▸ Import`）+ `Plugin ▸ Cube File Viewer Advanced` |
| 追加依存関係 | なし（MoleditPy 環境の RDKit, PyVista, NumPy, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. Cube ファイルを開く

`.cube` と `.cub` のファイルを開き、[Cube File Viewer](./Plugin-Cube-File-Viewer-JP) と同じ操作（等値、色、不透明度、スタイル、**Data set**）で等値面を描きます。256 MiB、10,000,000 グリッド点まで対応し、原子とフィールドのデータがそろい、座標が有限で、グリッドの軸が独立している必要があります。未保存の構造を置き換える前には確認します。新しい cube を開くと、開いているビューアは閉じます。別のプラグインやスクリプト（MCP Server 経由など）から開いた場合も同じです。

-----

## 2. 描画のオプション

**Advanced Rendering** には 2 つのタブがあります。

- **Scene**: **Env Texture**（`.png` か `.jpg` の画像。パスに空白を含めないでください）、**Shadows**、**Light Int**、**SSAO**、**Anti-Aliasing**、**EDL (Depth)**。
- **Orbital**: **Enable PBR**（**Metallic**、**Roughness**）、**Silhouette**、**Depth Peeling**。深度ピーリングは、重なった半透明の面を正しい順序で描きます。

深度ピーリングは、影、SSAO、EDL とは併用できません。一方をオンにすると、もう一方はオフになります。

**Preset** で設定の組を適用します。**Save** で自分の設定を保存し、**Reset All Settings** で既定に戻します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Cube File Viewer](./Plugin-Cube-File-Viewer-JP) — 標準の高速 Cube ビューア
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 分子構造表示に対する PBR/SSAO レンダリング
- [プラグイン: Mapped Cube Viewer](./Plugin-Mapped-Cube-Viewer-JP) — 電子密度等値面へのスカラー値マッピング

-----

*このページは **Cube File Viewer Advanced v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
