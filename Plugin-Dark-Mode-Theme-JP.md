# Plugin: Dark Mode Theme（日本語）

**Dark Mode Theme** は、プラグインが読み込まれている間、MoleditPy の画面に暗いスタイルシートを適用し、組み込みの結合・環テンプレート・鎖のツールバーアイコンを白にします。起動時に自動で適用され、メニュー項目はありません。

| | |
| :--- | :--- |
| ソース | moleditpy-plugins の [`plugins/Dark_Mode_Theme`](https://github.com/HiroYokoyama/moleditpy-plugins/tree/main/plugins/Dark_Mode_Theme) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | なし（自動で適用） |
| 追加の依存関係 | `PySide6-Essentials`（MoleditPy に含まれます） |

インストール方法については [Official Plugins](./Official-Plugins-JP) を参照してください。

-----

## 1. 動作

- MoleditPy の設定は変更せず、JSON にも何も書きません。保存済みの 2D・3D の背景色と `icon_foreground` はそのままです。
- 他のプラグインのツールバーアイコンは色を変えません。
- 通常の見た目に戻すには、プラグインを無効にして MoleditPy を再起動してください。ホストにプラグインのアンロード用コールバックがないため、起動中に無効にしてもスタイルシートとアイコンの色は戻りません。

-----

## 2. 無効にしても暗い背景が残る場合

古いプラグインの中には、`~/.moleditpy/settings.json` に `background_color: "#2b2b2b"` と `icon_foreground: "#FFFFFF"` を保存したものがあります。これらはユーザー自身の選択と区別できないため、更新や無効化では消えません。消すには、次のどちらかを行います。

- **Settings ▸ Reset All Settings** を実行して再起動します。すべての設定が初期化されるので、色は設定し直してください。
- MoleditPy を閉じて `settings.json` をバックアップし、好みの `background_color` に戻して `icon_foreground` を削除します。

-----

## 3. 関連ページ

- [Official Plugins](./Official-Plugins-JP) — プラグインの一覧
- [Settings Saver](./Plugin-Settings-Saver-JP)

-----

*このページは **Dark Mode Theme v2026.10.30** を対象に、2026-11-26 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
