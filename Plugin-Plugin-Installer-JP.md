# Plugin: Plugin Installer (日本語)

**Plugin Installer** は、MoleditPyの公式パッケージ・拡張マネージャーです。オンラインレジストリから最新プラグイン情報の取得、ワンクリックでのインストール・更新、依存ライブラリのチェック、本体のアップデート通知などを提供します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Plugin_Installer`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Plugin ▸ Plugin Installer...` (メニュー先頭ヘッダー部に固定配置) |
| 追加依存パッケージ | なし (PySide6 および Python標準ライブラリを利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## コマンドラインからインストール

`moleditpy` コマンドが使えるターミナルで実行してください。GitHub Pages から Plugin Installer をダウンロードし、インストール前に確認を求めます。表示されたメタデータを確認し、続行する場合は `y` を入力してください。コマンドの正常終了後に、ダウンロードした `plugin_installer.py` を削除します。その後、MoleditPy を起動または再起動します。

**Windows — PowerShell:**

```powershell
curl.exe -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py; if ($LASTEXITCODE -eq 0) { moleditpy --install-plugin .\plugin_installer.py; if ($LASTEXITCODE -eq 0) { Remove-Item -LiteralPath .\plugin_installer.py } }
```

**Linux / macOS / WSL — Bash または Zsh:**

```sh
curl -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py && moleditpy --install-plugin ./plugin_installer.py && rm -- ./plugin_installer.py
```

### `python -m` で実行する場合

Python モジュールとして起動する場合は、各コマンドの `moleditpy --install-plugin` を `python -m moleditpy --install-plugin`（Linux/macOS では `python3 -m moleditpy --install-plugin` でも可）に置き換えてください。MoleditPy をインストールした Python 環境を使います。確認とダウンロードファイルの削除は同じように動作し、下の自動承認版にも使えます。

### `y` も自動入力する場合

以下は確認への `y` も自動入力します。通常は、上のコマンドで表示されたメタデータを確認し、手動で承認する方法をおすすめします。自動承認は、配布元とプラグインの内容を確認したうえで使用してください。

**Windows — PowerShell:**

```powershell
curl.exe -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py; if ($LASTEXITCODE -eq 0) { 'y' | moleditpy --install-plugin .\plugin_installer.py; if ($LASTEXITCODE -eq 0) { Remove-Item -LiteralPath .\plugin_installer.py } }
```

**Linux / macOS / WSL — Bash または Zsh:**

```sh
curl -fL "https://hiroyokoyama.github.io/moleditpy-plugins/plugins/Plugin_Installer/plugin_installer.py" -o plugin_installer.py && printf 'y\n' | moleditpy --install-plugin ./plugin_installer.py && rm -- ./plugin_installer.py
```

-----

## 1. 主な機能

- **オンラインレジストリ同期**:
  - 公式レジストリ（`REGISTRY/plugins.json`）をバックグラウンドスレッドで非同期取得し、UIをブロックすることなく最新情報を取得します。
  - 現在インストールされている各プラグインのバージョンと照合し、更新可能なプラグインを色分け表示します。
- **依存パッケージ自動検出とインストールコマンド生成**:
  - 各プラグインが要求する必須依存関係およびオプション依存関係を解析。
  - Python の `importlib.metadata` を用いて不足パッケージを自動検出し、**Copy install command** ボタンで安全な `pip install ...` コマンドをクリップボードへコピーできます。
- **バージョン・OS適合性チェック**:
  - 対応MoleditPyバージョン指定（例: `>=5.0.0, <6.0.0`）や対応OS（Windows, macOS, Linux, WSL）を判定し、動作しない環境への誤インストールを防止します。
- **ライセンス情報**:
  - プラグイン詳細と Web の Plugin Explorer に、レジストリのライセンス識別子を表示します。情報がない場合は **Not specified** と表示し、依存ライブラリには別の条件が適用される場合があります。
- **起動時自動更新チェック**:
  - 起動時にバックグラウンドで最新版をチェックし、アップデートがある場合のみ通知ダイアログを表示する機能を備えています（オン／オフ可能）。
- **一括更新機能**:
  - 更新可能なプラグインを一度のクリックで一括ダウンロード・更新可能。
- **公開終了したプラグインの表示**:
  - レジストリで公開終了（非表示）になったプラグインがインストール済みの場合、**Stale**（無効化している場合は **Stale (Disabled)**）と表示します。レジストリに後継プラグインが登録されていれば、ツールチップと詳細にその名前を表示します。
  - Stale のプラグインは更新の推奨や **Update All** の対象から外れます。手動での再インストールと削除は引き続きできます。自動で移行することはありません。

-----

## 2. 基本的な操作手順

1. `Plugin ▸ Plugin Installer...` を開きます。
2. プラグイン一覧テーブルで状態（最新、更新あり、未インストール、Stale（公開終了））を確認します。
3. 行をクリックして詳細ダイアログを開くと、作者、説明、タグ、ライセンス、依存ライブラリが表示されます。
4. **Install** または **Update** をクリックしてプラグインを導入します。
5. 不足ライブラリがある場合は、ダイアログの「Copy install command」を押してターミナルで実行します。
6. インストーラーを閉じると、新しいプラグインが自動検出されメニューへ追加されます。

-----

## コマンドライン（MoleditPy 5.3.2 以降）

MoleditPy 5.3.2 以降では、エディタを開かずにインストーラーを実行できます。レジストリ、互換性の判定、SHA256 の照合、インストールの手順はダイアログと同じです。

```sh
moleditpy -r plugin_installer list              # インストール済みプラグインと状態
moleditpy -r plugin_installer list --all        # 未インストールのものも表示
moleditpy -r plugin_installer check             # MoleditPy とプラグインの更新を確認
moleditpy -r plugin_installer update --all      # 更新のあるプラグインをすべて更新
moleditpy -r plugin_installer update xyz_editor # 指定したプラグインを更新
moleditpy -r plugin_installer install pyscf_calculator
```

| コマンド | 内容 |
| :--- | :--- |
| `list [--all] [--json]` | 名前、レジストリ ID、インストール済みと最新のバージョン、状態を表示します。状態はダイアログと同じです（*Update Available*、*Up to date*、*Stale*、*Disabled* など）。 |
| `check [--json] [--exit-code]` | PyPI にある新しい MoleditPy、更新のあるプラグイン、公開終了したプラグインとその後継を表示します。`--exit-code` を付けると、更新できるものがある場合に終了コード `1` を返します。 |
| `update PLUGIN... \| --all` | インストール済みのプラグインを更新します。`--all` は *Update Available* のものをすべて対象にし、無効化したものは含め、Stale のものは除きます。名前で指定したプラグインが最新の場合は、`--reinstall` を付けない限りスキップします。 |
| `install PLUGIN...` | まだインストールしていないプラグインを導入し、不足している依存パッケージを `pip install` コマンドとともに表示します。 |

- プラグインはレジストリ ID（`list --all` の `Id` 列）または名前で指定します。大文字・小文字は区別しません。空白を含む名前は引用符で囲んでください。
- `update` と `install` は、実行内容を表示してから `Proceed? [y/N]` と確認します。`-y` / `--yes` で確認を省略できます。端末がない場合は `--yes` がないと実行しません。`--dry-run` は表示だけ行います。
- 別の MoleditPy・Python・OS を必要とするプラグインは、理由を表示してスキップします。`--force` で強制的に導入できます。SHA256 チェックサムがないレジストリ項目は、`--allow-unverified` を付けない限り導入しません。チェックサムが一致しない場合は、そのプラグインの導入を必ず中止します。
- 終了コード: `0` 成功または処理なし、`1` 失敗・スキップ・確認で中止、`2` 使い方の誤り、`3` レジストリを取得できない、または MoleditPy が 5.3.2 より古い。
- 起動中のエディタは読み込んだ時点のプラグインのまま動作します。更新後は MoleditPy を再起動してください。
- Python モジュールとして起動する場合は `python -m moleditpy -r plugin_installer ...` を使います。

-----

## 利用上の注意

インストール済み一覧には無効化したプラグインも表示します。プロジェクトページのボタンは HTTP(S) リンクを開きます。フォルダー型の更新に失敗した場合はインストールと設定を復元します。ダウンロードは100 MiB、展開後は256 MiB・10,000項目まで対応します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Python Console (日本語)](./Plugin-Python-Console-JP) — 組み込み対話型スクリプト環境
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — 設定プリセット管理

-----

*このページは **Plugin Installer v2026.11.22** を対象に、2026-11-22 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
