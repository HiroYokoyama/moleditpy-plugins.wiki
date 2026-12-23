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

## 1. 暗号化アーキテクチャと機能

- **Fernet 暗号化標準**: AES-128（CBCモード、PKCS7パディング）およびHMAC-SHA256認証タグを組み合わせ、データの盗聴と改ざんを確実に防ぎます。
- **堅牢な鍵導出**: 入力されたパスワードは、暗号論的に安全な16バイトのソルトと1,200,000回（2026.12.24.1 より前は100,000回）のストレッチングを行う `PBKDF2HMAC-SHA256` によって暗号化鍵に変換されます。
- **シームレスな上書き保存**: `.pmeenc` ファイルを開いた後は、通常のショートカット `Ctrl+S` (`File ▸ Save Project`) を押すだけで、そのセッションの暗号鍵を用いて自動的に再暗号化保存されます（毎回パスワードを入力する必要はありません）。未保存の確認で「Yes」を選んだときも同じです。`.pmeenc` を開いている間、もう一方の項目は **Save Project As (Not Encrypted)...** になり、平文のファイルを書く前に警告します（2026.12.23）。
- **ドラッグ＆ドロップ対応**: `.pmeenc` ファイルをMoleditPyウィンドウにドラッグ＆ドロップすると、パスワード入力ダイアログが表示され、即座に復号・展開されます。
- **メモリ上のセキュリティ**: ドキュメントの新規作成やクリア時には、メモリ内の暗号鍵とソルトが直ちに消去されます。

-----

## 2. ファイルフォーマット構造 (`.pmeenc`)

書き出される `.pmeenc` ファイルは以下のようなJSON構造になっています:
```json
{
  "version": 1,
  "salt": "<base64エンコードされた16バイトソルト>",
  "encrypted_data": "<base64エンコードされたFernetトークン (IV + 暗号文 + HMAC)>"
}
```

-----

## 3. 基本的な操作手順

1. `File ▸ Export ▸ Export Encrypted (.pmeenc)...` を選択します。
2. パスワード入力ダイアログでパスワードを 2 回入力します（2026.12.24）。
3. 保存先を指定して `.pmeenc` ファイルを出力します。
4. 以降の編集作業中は、通常の `Ctrl+S` で暗号化されたまま最新状態が上書きされます。
5. 再度開く際は、ファイルをドラッグ＆ドロップしてパスワードを入力します。

-----

## 利用上の注意

暗号化プロジェクトの保存に失敗した場合は既存ファイルを保持します。読み込み時に復号したプロジェクトデータを確認し、平文64 MiBまで対応します。

-----

## 4. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Metadata Saver (日本語)](./Plugin-Metadata-Saver-JP) — プロジェクトへのメタデータ・実験ノート添付
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — アプリケーション設定の永続化

-----

*このページは **Encrypted Project v2026.12.24.1** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
