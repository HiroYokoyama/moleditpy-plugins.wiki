# Plugin: Plugin Installer (日本語)

**Plugin Installer** は、MoleditPyの公式パッケージ・拡張マネージャーです。オンラインレジストリから最新プラグイン情報の取得、ワンクリックでのインストール・更新、依存ライブラリのチェック、本体のアップデート通知などを提供します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Plugin_Installer`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| メニュー配置 | `Plugin ▸ Plugin Installer...` (メニュー先頭ヘッダー部に固定配置) |
| 追加依存パッケージ | なし (PyQt6 および Python標準ライブラリを利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **オンラインレジストリ同期**:
  - 公式レジストリ（`REGISTRY/plugins.json`）をバックグラウンドスレッドで非同期取得し、UIをブロックすることなく最新情報を取得します。
  - 現在インストールされている各プラグインのバージョンと照合し、更新可能なプラグインを色分け表示します。
- **依存パッケージ自動検出とインストールコマンド生成**:
  - 各プラグインが要求する必須依存関係およびオプション依存関係を解析。
  - Python の `importlib.metadata` を用いて不足パッケージを自動検出し、**Copy install command** ボタンで安全な `pip install ...` コマンドをクリップボードへコピーできます。
- **バージョン・OS適合性チェック**:
  - 対応MoleditPyバージョン指定（例: `>=4.0.0, <5.0.0`）や対応OS（Windows, macOS, Linux, WSL）を判定し、動作しない環境への誤インストールを防止します。
- **起動時自動更新チェック**:
  - 起動時にバックグラウンドで最新版をチェックし、アップデートがある場合のみ通知ダイアログを表示する機能を備えています（オン／オフ可能）。
- **一括更新機能**:
  - 更新可能なプラグインを一度のクリックで一括ダウンロード・更新可能。

-----

## 2. 基本的な操作手順

1. `Plugin ▸ Plugin Installer...` を開きます。
2. プラグイン一覧テーブルで状態（最新、更新あり、未インストール）を確認します。
3. 行をクリックして詳細ダイアログを開くと、作者、説明、タグ、依存ライブラリが表示されます。
4. **Install** または **Update** をクリックしてプラグインを導入します。
5. 不足ライブラリがある場合は、ダイアログの「Copy install command」を押してターミナルで実行します。
6. インストーラーを閉じると、新しいプラグインが自動検出されメニューへ追加されます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Python Console (日本語)](./Plugin-Python-Console-JP) — 組み込み対話型スクリプト環境
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — 設定プリセット管理

-----

## 現在の動作とデータの扱い

無効化したプラグインもインストール済み一覧に表示します。プロジェクトページのボタンは HTTP(S) の project URL を開き、クエリやフラグメント付きの ZIP URL も認識します。フォルダ型プラグインの更新に失敗した場合は以前のインストールと設定を復元し、依存パッケージの指定から pip のコマンドオプションを注入することはできません。ダウンロードは100 MiB、展開後のアーカイブは256 MiB・10,000項目までで、不正なパスとシンボリックリンクを拒否します。

-----

*このページは **Plugin Installer v2026.10.13** を対象に、2026-10-12 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
