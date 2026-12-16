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

`molibrary_plugin.py` を導入し、Molibrary サーバーを起動して接続 URL（初期値 `http://127.0.0.1:5000`）を設定します。文字列・部分構造・類似度の検索モードを選び、結果の構造を読み込めます。ネットワーク検索はワーカースレッドで動作し、閉じる際は遅延要求を取り消し、稼働中の要求が終了してからウィジェットを破棄します。

接続先サーバーに検索条件と検索構造が送信されます。共有サーバーを利用する場合は、接続先と取り扱うデータを確認してください。[互換性とセキュリティ](./Compatibility-and-Security-JP)も参照してください。

-----

*このページは **Molibrary Browser v2.0.1** を対象に、2026-12-16 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
