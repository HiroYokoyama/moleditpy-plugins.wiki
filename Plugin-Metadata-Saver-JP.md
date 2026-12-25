# Plugin: Metadata Saver (日本語)

**Metadata Saver** は、プロジェクトの保存日時、ファイルパス、OSユーザー名、ホスト名、OSバージョン、インストール済みプラグイン一覧、カスタム実験ノートなどのトレーサビリティ情報を `.pmeprj` プロジェクトファイル内部に自動記録するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Metadata_Saver`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Settings ▸ Metadata Saver...` (プロジェクト保存・読み込みに連動) |
| 追加依存パッケージ | なし (Python標準ライブラリおよび PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

> [!WARNING]
> 収集されるメタデータには、OSユーザー名や絶対パス、ホスト名など個人のプライバシーや環境情報が含まれます。**不特定多数に配布・公開するプロジェクトファイルでは、本プラグインの保存設定にご注意ください。**

-----

## 1. 記録可能なメタデータ項目

設定ダイアログから、記録する項目を個別にオン／オフできます:

| キー | 項目名 | 説明 |
| :--- | :--- | :--- |
| `saved_at` | Save Timestamp | 保存時の世界協定時（UTC, ISO 8601形式） |
| `saved_path` | Save File Path | 保存先のローカル絶対パス |
| `username` | Username | OSのログインユーザー名 |
| `hostname` | Hostname | コンピュータのホスト名 |
| `os_name` | OS Name | OS名 (Windows, Linux, Darwin) |
| `os_version` | OS Version | OSのビルド・バージョン詳細文字列 |
| `os_release` | OS Release | OSリリース識別子 (例: 10, 11, Ubuntu 22.04) |
| `machine` | Machine Architecture | CPUアーキテクチャ (AMD64, x86_64, arm64) |
| `platform_full` | Full Platform String | プラットフォーム詳細識別文字列 |
| `python_version` | Python Version | 実行中のPythonバージョン |
| `app_version` | App Version | MoleditPy本体のバージョン |
| `installed_plugins`| Installed Plugins | インストールされているプラグイン名とバージョンのリスト |
| `note` | Custom Note | ユーザーが任意に記述した実験メモやバージョン注記 |

-----

## 2. 基本的な操作手順

**Enable Metadata Saver** は既定でオンです。プラグインを入れると、保存するすべてのプロジェクトにメタデータが追加されます。**Installed Plugins** と **Custom Note** を除く項目は、既定で記録されます。

1. `Settings ▸ Metadata Saver...` を開きます。
2. 記録する項目を選びます。何も記録しない場合は **Enable Metadata Saver (capture metadata on every Save)** をオフにします。
3. 必要に応じて **Custom Note** をオンにし、メモを入力します。
4. **Preview current capture** で、埋め込まれる内容を確認します。
5. **Save Settings** を押します。設定はプラグインと同じ場所の `metadata_saver.json` に保存されます。
6. プロジェクトを保存します（`Ctrl+S` または `File ▸ Save`）。選んだメタデータが `.pmeprj` に書き込まれます。

プロジェクトを開くと、ダイアログの **Metadata in current project** 欄で内容を確認できます。**Silence privacy notice in console on save** は、コンソールの通知を消します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — 表示・動作設定プリセットの管理
- [Plugin: Encrypted Project (日本語)](./Plugin-Encrypted-Project-JP) — パスワード保護暗号化保存

-----

*このページは **Metadata Saver v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
