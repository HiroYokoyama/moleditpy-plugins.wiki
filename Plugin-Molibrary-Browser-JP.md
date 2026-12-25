# プラグイン: Molibrary Browser

ローカルの Molibrary サーバーから、名前・文字列・部分構造・類似度で化合物を検索し、MoleditPy に構造を読み込みます。プラグインとサーバーは HTTP で通信します。

| | |
| :--- | :--- |
| リポジトリ | [chem_db_web](https://github.com/HiroYokoyama/chem_db_web) |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| 対応Python | `>=3.9, <3.15`（別サーバーは Python 3.10+） |
| メニュー位置 | `Database ▸ Molibrary` |
| 依存関係 | 本体の PySide6 と RDKit。サーバーは別途起動します |
| プラグイン本体のライセンス | LGPL-3.0-or-later。別サーバーは GPLv3 |

`molibrary_plugin.py` をインストールし、Molibrary サーバーを起動します。**Server** 欄にサーバーの URL を入力します（初期値 `http://127.0.0.1:5000`）。URL は次回も保持されます。

- **Search Mode**: **Text**、**Exact (InChI Key)**、**Substructure / Fragment**、**Similarity**（**Threshold** の既定値は 0.50）から選びます。**Current Molecule** は MoleditPy で開いている分子で検索し、**All** は全化合物を一覧表示します。
- **Load into MoleditPy** は、選んだ化合物の構造を 2D エディタに読み込みます。**Open in Browser**（またはダブルクリック）でサーバー上のページを開きます。
- **Add New Entry** はサーバーに化合物を登録します。現在の分子があれば入力欄に反映されます。

接続先サーバーに検索条件と検索構造が送信されます。共有サーバーを利用する場合は、接続先と取り扱うデータを確認してください。[互換性とセキュリティ](./Compatibility-and-Security-JP)も参照してください。

-----

*このページは **Molibrary Browser v2.0.1** を対象に、2026-12-16 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
