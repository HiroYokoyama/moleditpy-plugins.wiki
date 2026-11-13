# Plugin: Crash Traceback Logger（日本語）

MoleditPy がネイティブコード内でクラッシュした際に、Python のトレースバックを記録します。GUI にターミナルが表示されない場合にも利用できます。クラッシュの防止や未保存データの復元は行いません。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_crash_traceback_logger`](https://github.com/HiroYokoyama/moleditpy_crash_traceback_logger) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | なし。プラグイン初期化時に自動実行 |
| 追加依存パッケージ | なし。Python 標準の `faulthandler` を使用 |

## 導入とログの確認

Plugin Installer から **Crash Traceback Logger** を導入するか、[リリースページ](https://github.com/HiroYokoyama/moleditpy_crash_traceback_logger/releases/latest)の ZIP をインストールし、MoleditPy を再起動します。重複して導入しないでください。以前の診断用ファイル `crash_traceback_log.py` がある場合は削除します。

ログは `~/.moleditpy/faulthandler.log` に追記されます。有効になった各セッションの日時、プロセス ID、プラグインと Python のバージョンを記録します。Windows の `~` は通常 `C:\Users\<username>` です。

クラッシュ後は、最後のセッションのトレースバックを確認してください。記録内容は障害の種類や環境によって異なります。初期化前のクラッシュ、通常の捕捉済み例外、GUI のフリーズは記録対象ではありません。`PYTHONFAULTHANDLER=1` などによる既存ハンドラーは維持し、その場合はこのプラグインによるファイル記録を開始しません。

## 無効化とログの管理

プラグインを無効化するかファイルを削除し、MoleditPy を再起動します。実行中のセッションでは、無効化だけで既存のハンドラーは解除されません。対象は現在のプロセスで、別のワーカープロセスは含みません。

ログの自動ローテーションはありません。保存や削除はすべての MoleditPy プロセスを終了してから行い、記録中に移動・置換しないでください。ログはローカルに保存し、自動送信しません。共有前にローカルパスやユーザー名を確認してください。

関連情報は [Official Plugins（日本語）](./Official-Plugins-JP) と[プロジェクト README](https://github.com/HiroYokoyama/moleditpy_crash_traceback_logger#readme)を参照してください。

-----

*このページは **Crash Traceback Logger v1.0.0** を対象に、2026-11-14 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
