# Plugin: Encrypted Project (日本語)

**Encrypted Project** は、MoleditPyのプロジェクトファイルをパスワード付きのAES-128認証付き暗号化形式（`.pmeenc`）で保存し、未発表の分子構造や機密研究データを安全に保護するセキュリティプラグインです。

> [!WARNING]
> **`.pmeenc` ファイルを共有するすべてのコンピュータを v2026.12.24.1 へ更新してください。** このバージョンで保存したファイルは以前のバージョンでは開けず、パスワードが違うと表示されます。以前のファイルは今までどおり開けます。一度保存し直すと、強化した鍵導出に切り替わります。
>
> **v2026.10.19 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、開いている `.pmeenc` で Ctrl+S を押しても暗号化ファイルは更新されませんでした。平文の `.pmeprj` の保存が提案され、その後の保存はすべて**暗号化されていない**ファイルに書かれていました。`.pmeenc` と同じ場所に `.pmeprj` がないか確認してください。そちらの内容のほうが新しいことがあります。開いて `File ▸ Export ▸ Export Encrypted (.pmeenc)...` で書き出し直し、新しいファイルが開けることを確かめてから、平文のファイルを削除してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Encrypted_Project`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Export ▸ Export Encrypted (.pmeenc)...` (`.pmeenc` の自動オープンにも対応) |
| 追加依存パッケージ | `cryptography` |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 保存と読み込み

1. `File ▸ Export ▸ Export Encrypted (.pmeenc)...` を選び、ファイル名を指定します。
2. パスワードを2回入力します。忘れたパスワードは復元できません。
3. 再度開くときは、ファイルを MoleditPy にドロップするか通常どおり開いて、パスワードを入力します。

`.pmeenc` を開いている間は、`Ctrl+S`（`File ▸ Save Project`）でパスワードを再入力せずに暗号化して上書き保存します。未保存の確認で「Yes」を選んだときも同じです。もう一方のメニュー項目は **Save Project As (Not Encrypted)...** になり、平文のファイルを書く前に警告します。

書き込みに失敗した場合、既存のファイルは残ります。プロジェクトは暗号化前で 64 MiB まで扱えます。新しいドキュメントを作ると、パスワードから作った鍵は破棄されます。

-----

## 2. 暗号方式

- **暗号**: Fernet（CBC モードの AES-128 と HMAC-SHA256 認証）。改ざんされたファイルは開けません。
- **鍵導出**: SHA-256 を使う `PBKDF2HMAC`（1,200,000 回）と、16 バイトの乱数ソルト。

-----

## 3. ファイル形式 (`.pmeenc`)

`.pmeenc` はバイナリ形式で、識別子 `PMEENC`、形式のバージョン、繰り返し回数、ソルト、Fernet トークンの順に並びます。ソルトと繰り返し回数は秘密情報ではありません。

-----

## 4. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Metadata Saver (日本語)](./Plugin-Metadata-Saver-JP) — プロジェクトへのメタデータ・実験ノート添付
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — アプリケーション設定の永続化

-----

*このページは **Encrypted Project v2026.12.24.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
