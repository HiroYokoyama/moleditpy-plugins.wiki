# Plugin: PubChem Name Resolver (日本語)

**PubChem Name Resolver** は、慣用名、IUPAC組織名、CAS登録番号、SMILES文字列から [PubChem REST API](https://pubchem.ncbi.nlm.nih.gov/) を検索し、取得した化学構造をMoleditPyのワークスペースへ直接ロードするプラグインです。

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

## 1. 主な機能

- **多彩な検索条件**:
  - **Auto (Name/CAS)**: 一般名・慣用名（「アスピリン」「カフェイン」など）、IUPAC名、CAS番号から柔軟にPubChemを照会。
  - **SMILES**: SMILES文字列の直接検証と構造展開。
- **候補リストブラウザ**:
  - 検索結果をテーブル形式（化合物名、分子式、SMILES）で一覧表示。
  - 異性体や類似候補の中から目的の分子を目視で選んでからインポート可能。
- **ワークスペースへの直接取り込み**:
  - 選択した化合物をワンクリックでMoleditPyの編集画面へ展開します。

-----

## 2. 基本的な操作手順

1. `Plugin ▸ PubChem Name Resolver` を開きます。
2. 入力欄に化合物名やCAS番号（例: `Ibuprofen`）を入力し、Enterキーを押すか **Search** をクリックします。`(+/-)-menthol` のように `/` を含む名前も検索できます。サーバーのエラーを「Not found」と表示することもなくなりました（2026.12.24）。
3. テーブルに表示された候補一覧を確認します。
4. 目的の分子を選択し、**Load into MoleditPy** をクリックします。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: PubChem Structure Identifier (日本語)](./Plugin-PubChem-Structure-Identifier-JP) — 現在開いている分子のPubChem同定と物性取得
- [Plugin: OPSIN Name to Structure (日本語)](./Plugin-OPSIN-Name-to-Structure-JP) — オフラインIUPAC名構造変換
- [Plugin: DECIMER Image Importer (日本語)](./Plugin-DECIMER-Image-Importer-JP) — 画像からの化学構造自動認識

-----

*このページは **PubChem Name Resolver v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
