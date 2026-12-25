# プラグイン: Atom Colorizer

**Atom Colorizer** は、MoleditPy の 3D ビューで選んだ原子に好きな色を付けるプラグインです。色はプロジェクトファイルに保存されます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Atom_Colorizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Atom Colorizer` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 原子の着色

1. ウィンドウを開くと、3D ビューが **3D Select** モードになります。
2. 3D ビューで原子をクリックします。原子番号（0 始まり）が **Selection** 欄に表示されます。この欄に直接入力することもできます。
3. **Choose Color** で色を選び（初期値は赤）、**Apply Color** をクリックします。

**Reset to Element Colors** は、すべての原子を元素の色に戻します。ウィンドウを閉じると選択が解除され、元の 3D モードに戻ります。

-----

## 2. 保存

色は `.pmeprj` プロジェクトファイルに保存され、開き直すと復元されます。`File ▸ New` で消えます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Bond Colorizer](./Plugin-Bond-Colorizer-JP) — 特定の結合へのカスタムカラー適用
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと高度な陰影効果

-----

*このページは **Atom Colorizer v2026.12.26** を対象に、2026-12-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
