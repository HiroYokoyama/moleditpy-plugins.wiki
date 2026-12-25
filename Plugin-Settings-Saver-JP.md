# Plugin: Settings Saver (日本語)

**Settings Saver** は、MoleditPy の設定を名前付きプリセットとして管理し、プロジェクトファイルに設定を保存することもできるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Settings_Saver`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Settings ▸ Presets...` |
| 追加依存パッケージ | なし (Python標準ライブラリおよび PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. プリセット

`Settings ▸ Presets...` を開きます。

- **Save New...**: 現在の設定をプリセットとして保存します。
- **Load Preset**（またはダブルクリック）: 選んだプリセットをすぐに適用します。
- **Edit...**: プリセット名、キー、値を編集します。チェックを外したキーは読み込み時に適用しません。
- **Delete**: 選んだプリセットを削除します。
- **Export...** / **Import...**: 選んだプリセットまたは全プリセットを JSON に書き出し、読み込みます。

プリセットはプラグインと同じ場所の `settings_saver.json` に保存します。

-----

## 2. プロジェクトの設定

- **Save Settings to Project (This Project Only)**: プロジェクトの保存時に、現在の設定を `.pmeprj` ファイルに保存します。有効な間は、ご自身の設定ファイルを上書きしません。
- **Default: Always enable for new projects**: 新しいプロジェクトで上のオプションを常に有効にします。
- **Set as Global Default**（プロジェクトへの保存が有効なときに使えます）: 確認のうえ、現在の設定で `settings.json` を上書きします。

設定を埋め込んだプロジェクトを開くと、その設定を適用します。新しいドキュメントでは、ご自身の設定に戻ります。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Metadata Saver (日本語)](./Plugin-Metadata-Saver-JP) — 保存時のメタデータ・追跡情報埋め込み
- [Plugin: Advanced Rendering (日本語)](./Plugin-Advanced-Rendering-JP) — PBRライティングと影の設定
- [Plugin: Atom Colorizer (日本語)](./Plugin-Atom-Colorizer-JP) — 元素カラーパレットのカスタマイズ

-----

*このページは **Settings Saver v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
