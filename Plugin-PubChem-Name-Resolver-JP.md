# Plugin: PubChem Name Resolver (日本語)

**PubChem Name Resolver** は、慣用名、IUPAC 名、CAS 番号で [PubChem](https://pubchem.ncbi.nlm.nih.gov/) を検索し、構造を MoleditPy に読み込むプラグインです。SMILES を直接入力することもできます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/PubChem_Name_Ressolver`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ PubChem Name Resolver` |
| 追加依存パッケージ | `requests` (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 検索

1. `Plugin ▸ PubChem Name Resolver` を開きます。
2. 入力の種類を選びます。
   - **Auto (Name/CAS)**（既定）: PubChem を検索します。`(+/-)-menthol` のように `/` を含む名前も検索できます。
   - **SMILES**: お使いのコンピュータで SMILES を確認します。PubChem には送信しません。
3. 検索語を入力し、**Enter** キー（または **Search Online**）を押します。
4. 表（**Name/Synonym**、**Formula**、**SMILES**）の行を選び、**Load to 2D Editor** を押します。

-----

## 2. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: PubChem Structure Identifier (日本語)](./Plugin-PubChem-Structure-Identifier-JP) — 現在開いている分子のPubChem同定と物性取得
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — オフラインIUPAC名構造変換
- [Plugin: DECIMER Image Importer (日本語)](./Plugin-DECIMER-Image-Importer-JP) — 画像からの化学構造自動認識

-----

*このページは **PubChem Name Resolver v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
