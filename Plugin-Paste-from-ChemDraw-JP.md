# Plugin: Paste from ChemDraw (日本語)

**Paste from ChemDraw** は、PerkinElmer ChemDraw で描画・コピーした分子構造を、クリップボード経由（`MDLCT` / `MDLSK` 形式）で MoleditPy へ直接貼り付けて即座に3Dモデル化できるプラグインです。

> [!WARNING]
> **v2026.12.23 以前をお使いの方は v2026.12.24 へ更新してください。** ラジカルが失われ、一部の電荷が読まれないことがありました。貼り付けたラジカルと、電荷が複数ある分子を確認してください。
>
> **v2026.10.19 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、クリップボードのテキストに改行がないとき、2 つ以上の電荷が別の原子に付くことがありました（ニトロベンゼンが N(+1) O(+1) になる）。貼り付けたニトロ化合物・双性イオン・塩の電荷を確認してください。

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

## 1. 主な機能

- **ChemDraw独自クリップボードの直接解釈**: ChemDraw の標準クリップボード MIME 形式（`MDLCT`, `application/x-qt-windows-mime;value="MDLCT"`, `MDLSK`）をパースし、2Dスケッチのトポロジーを忠実に読み込みます。
- **直感的なショートカット**: `Ctrl+Shift+V` にバインドされており、ChemDraw でコピーした直後にワンキーで貼り付け可能です。
- **2Dから3Dへの自動コンバージョン**: 読み込まれた2D構造と立体化学情報を RDKit 表現へ変換し、自動的に歪みの少ない初期3D配座を生成します。
- **電荷・結合次数の保持**: 形式電荷、多重結合（単結合、二重結合、三重結合、芳香族結合）、ヘテロ原子の情報が正しく保持されます。

-----

## 2. 基本的な操作手順

1. ChemDraw 上で任意の分子構造を選択し、`Ctrl+C` でコピーします。
2. MoleditPy に切り替え、`Ctrl+Shift+V` を押すかメニューの `Edit ▸ Paste from ChemDraw` をクリックします。
3. クリップボードの分子が解析され、即座にMoleditPyの3D編集画面に配置されます。

-----

## 利用上の注意

貼り付け時に ChemDraw のくさび結合・破線くさび結合の立体情報を保持します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Paste XYZ (日本語)](./Plugin-Paste-XYZ-JP) — クリップボードからの直交座標貼り付け
- [Plugin: DECIMER Image Importer (日本語)](./Plugin-DECIMER-Image-Importer-JP) — 画像からの化学構造自動認識
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — IUPAC名等からの構造生成

-----

*このページは **Paste from ChemDraw v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
