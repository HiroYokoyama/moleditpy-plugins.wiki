# プラグイン: Bond Colorizer

**Bond Colorizer** は、MoleditPy の 3D ビューで選んだ結合に好きな色を付けるプラグインです。色はプロジェクトファイルに保存されます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Bond_Colorizer`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Bond Colorizer` |
| 追加依存関係 | なし（MoleditPy 環境の NumPy, PyVista, PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. 結合の着色

1. ウィンドウを開くと、3D ビューが **3D Select** モードになります。
2. 結合の両端の原子をクリックします。結合は `0-1, 2-3` のような原子の組で表示されます。最初の欄に結合 ID（0 始まり）を入力して指定することもできます。
3. **Choose Color** で色を選び（初期値は赤）、**Apply Color** をクリックします。

**Reset to Default Bond Color** は、すべての結合の色指定を解除します。ウィンドウを閉じると選択が解除され、元の 3D モードに戻ります。

-----

## 2. 保存

色は `.pmeprj` プロジェクトファイルに保存され、開き直すと復元されます。`File ▸ New` で消えます。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Atom Colorizer](./Plugin-Atom-Colorizer-JP) — 原子のカスタム着色
- [プラグイン: Advanced Rendering](./Plugin-Advanced-Rendering-JP) — 物理ベースレンダリングと高度な陰影効果

-----

*このページは **Bond Colorizer v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
