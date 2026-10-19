# プラグイン: Bond Colorizer

**Bond Colorizer** は、MoleditPy の 3D ビューア上で特定の化学結合を選択し、結合シリンダーに任意のカスタムカラーを適用してプロジェクトファイルに保存するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Bond_Colorizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Bond Colorizer...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 結合の選択とカラーリング

- **結合の指定**: 結合インデックスの指定、または結合している2つの原子番号ペア（$A-B$）を指定して対象結合を選択。
- **強調表示**: 配位結合、反応機構における開裂予定結合、キレーション部位、水素結合などを特定の色で目立たせることができます。
- **リセット機能**: 結合色を標準の各元素色による2分割表示に戻すことができます。

-----

## 2. プロジェクトへの保存

- **永続化**: 変更された結合カラー情報は、セーブ／ロードハンドラによりプロジェクトファイル（`.pme` / `.pmeraw`）にそのまま記録されます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Atom Colorizer](./Plugin-Atom-Colorizer-JP) — 原子のカスタム着色
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと高度な陰影効果

-----

*このページは **Bond Colorizer v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
