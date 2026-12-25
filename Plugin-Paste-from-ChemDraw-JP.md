# Plugin: Paste from ChemDraw (日本語)

**Paste from ChemDraw** は、ChemDraw でコピーした構造を MoleditPy の 2D エディタに貼り付けるプラグインです。ChemDraw のクリップボード形式（`MDLCT` / `MDLSK`）を読み取ります。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Paste_from_ChemDraw`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL (クリップボード元に ChemDraw が必要) |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Edit ▸ Paste from ChemDraw` (`Ctrl+Shift+V`) |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 貼り付け

1. ChemDraw で構造を選択し、`Ctrl+C` を押します。
2. MoleditPy で `Ctrl+Shift+V` を押すか、`Edit ▸ Paste from ChemDraw` を選びます。

構造は 2D の描画の表示中央に、既存の図に追加する形で貼り付けます。原子、形式電荷、ラジカル、結合次数（芳香環は単結合と二重結合の交互表記）、くさび結合と破線くさび結合を保持します。3D 構造は作らないので、通常どおり MoleditPy で変換してください。MOL ブロックを含むクリップボードのテキストも貼り付けられます。

このプラグインは ChemDraw 25.5 で開発しています。

-----

## 2. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Paste XYZ (日本語)](./Plugin-Paste-XYZ-JP) — クリップボードからの直交座標貼り付け
- [Plugin: DECIMER Image Importer (日本語)](./Plugin-DECIMER-Image-Importer-JP) — 画像からの化学構造自動認識
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — IUPAC名等からの構造生成

-----

*このページは **Paste from ChemDraw v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
