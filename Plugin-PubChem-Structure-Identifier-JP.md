# Plugin: PubChem Structure Identifier (日本語)

**PubChem Structure Identifier** は、MoleditPyで現在開いている分子から標準InChIKeyをローカル計算し、[PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) を照会して慣用名、IUPAC組織名、分子式、精密分子量などの基本物性を取得・同定するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/PubChem_Structure_Identifier`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ PubChem Structure Identifier` |
| 追加依存パッケージ | なし (Python標準ライブラリおよび MoleditPy の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 分子の同定

1. MoleditPy で構造を描くか読み込みます。
2. `Plugin ▸ PubChem Structure Identifier` を選びます。

InChIKey は 2D の構造式からお使いのコンピュータで計算します。読める構造式がない場合は 3D 構造を使います。計算した InChIKey を PubChem に送信します。

ウィンドウには、一般名、IUPAC 名、分子式、分子量、InChIKey と、どの構造を使ったか（**Identified From**）を表示します。**Copy Info** で名称、分子式、分子量、InChIKey をクリップボードにコピーします。

-----

## 2. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: PubChem Name Resolver (日本語)](./Plugin-PubChem-Name-Resolver-JP) — 名称やCAS番号によるPubChem候補検索
- [Plugin: Compound Info Report (日本語)](./Plugin-Compound-Info-Report-JP) — ローカルでの物理化学プロパティ計算
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — 系統名からの構造自動構築

-----

*このページは **PubChem Structure Identifier v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
