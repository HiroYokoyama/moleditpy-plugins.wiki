# Plugin: PubChem Structure Identifier (日本語)

**PubChem Structure Identifier** は、MoleditPyで現在開いている分子から標準InChIKeyをローカル計算し、[PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) を照会して慣用名、IUPAC組織名、分子式、精密分子量などの基本物性を取得・同定するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/PubChem_Structure_Identifier`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| メニュー配置 | `Plugin ▸ PubChem Structure Identifier` |
| 追加依存パッケージ | なし (Python標準ライブラリおよび MoleditPy の RDKit, PyQt6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **InChIKeyによる分子同定**:
  - 編集中の分子から RDKit を用いて一意な InChIKey をローカルで高速生成。
  - PubChem の PUG-REST Webサービスに照会し、データベース内の化合物レコードと完全一致検索を行います。
- **化合物詳細ダイアログ**:
  - 一般名・慣用名（Common Name）、IUPAC名、分子式（Formula）、分子量（Mol. Weight）、InChIKey を見やすく整理してダイアログ表示。
  - **Copy Details** ボタンにより、実験ノートや論文執筆用にワンクリックで全項目をクリップボードへコピー可能。

-----

## 2. 基本的な操作手順

1. MoleditPy で分子を描画または読み込みます。
2. メニューから `Plugin ▸ PubChem Structure Identifier` を選択します。
3. 自動的にInChIKeyが算出され、PubChemへ問い合わせが行われます。
4. 化合物情報ダイアログが開き、同定された名称や分子量が表示されます。
5. **Copy Details** をクリックして結果をコピーします。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: PubChem Name Resolver (日本語)](./Plugin-PubChem-Name-Resolver-JP) — 名称やCAS番号によるPubChem候補検索
- [Plugin: Compound Info Report (日本語)](./Plugin-Compound-Info-Report-JP) — ローカルでの物理化学プロパティ計算
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — 系統名からの構造自動構築

-----

## 現在の動作とデータの扱い

名前などの外部プロパティは、リッチテキストのダイアログやレポートに含める前にエスケープします。PubChem から取得した文字列が結果表示へ HTML を注入することはありません。

-----

*このページは **PubChem Structure Identifier v2026.10.09** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
