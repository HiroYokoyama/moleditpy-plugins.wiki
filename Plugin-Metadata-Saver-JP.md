# Plugin: Metadata Saver (日本語)

**Metadata Saver** は、プロジェクトの保存日時、ファイルパス、OSユーザー名、ホスト名、OSバージョン、インストール済みプラグイン一覧、カスタム実験ノートなどのトレーサビリティ情報を `.pmeprj` プロジェクトファイル内部に自動記録するプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Metadata_Saver`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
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
| `platform_full` | Platform String | プラットフォーム詳細識別文字列 |
| `python_version` | Python Version | 実行中のPythonバージョン |
| `app_version` | App Version | MoleditPy本体のバージョン |
| `installed_plugins`| Installed Plugins | インストールされているプラグイン名とバージョンのリスト |
| `note` | Custom Note | ユーザーが任意に記述した実験メモやバージョン注記 |

-----

## 2. 基本的な操作手順

1. `Settings ▸ Metadata Saver...` を開きます。
2. 記録したいメタデータ項目のチェックボックスを選択します。
3. （任意）**Custom Note** に実験メモやバージョン番号などを入力します。
4. **Live Preview** を押すと、現時点で記録されるデータの内容を確認できます。
5. **Save Settings** をクリックします。
6. プロジェクトを通常通り保存（`Ctrl+S` または `File ▸ Save`）すると、選択されたメタデータがプロジェクトファイルに埋め込まれます。
7. 再度プロジェクトを開いた際、本ダイアログの「Metadata Viewer」で過去の保存情報を確認できます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — 表示・動作設定プリセットの管理
- [Plugin: Encrypted Project (日本語)](./Plugin-Encrypted-Project-JP) — パスワード保護暗号化保存

-----

*このページは **Metadata Saver v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
