# プラグイン: Atom Colorizer

**Atom Colorizer** は、MoleditPy の 3D ビューア（PyVista）上で特定の原子または原子群を選択し、ユーザー定義のカスタムカラーを適用してプロジェクトファイルへ永続保存するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Atom_Colorizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugins ▸ Atom Colorizer...` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 原子の選択と着色

- **多様な選択方法**: 原子インデックスの指定、元素種による一括選択、または 3D ビューア上での直接クリックによる選択に対応。
- **カラーパレット**: 標準の RGB / HSV カラーピッカーやプリセットパレットから任意の色を割り当て可能。反応活性部位、同位体標識、配位中心金属などを視覚的に際立たせることができます。
- **リセット機能**: 選択した原子、または分子全体の着色をワンクリックで標準の CPK 元素配色に戻せます。

-----

## 2. プロジェクトへの保存

- **配色の永続化**: 適用された原子カラー設定は、セーブ／ロードハンドラにより MoleditPy のプロジェクトファイル（`.pme` / `.pmeraw`）にそのまま記録されます。次回プロジェクトを開いた際にも設定した配色が完全に復元されます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Bond Colorizer](./Plugin-Bond-Colorizer-JP) — 特定の結合へのカスタムカラー適用
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと高度な陰影効果

-----

*このページは **Atom Colorizer v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
