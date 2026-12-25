# Plugin: Plugin Installer (日本語)

**Plugin Installer** は、MoleditPy 公式のプラグイン管理ツールです。オンラインレジストリからプラグインをインストール・更新・削除し、不足している依存パッケージと MoleditPy の新しいリリースを知らせます。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Plugin_Installer`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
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

## 1. インストーラーの使い方

1. `Plugin ▸ Plugin Installer...` を開きます。
2. 一覧には、プラグインが名前順に、インストール済みと最新のバージョン、状態とともに表示されます。**Search** で名前や作者を絞り込めます。
3. 行の **Install**、**Update**、**Reinstall** をクリックします。行をダブルクリックすると、作者、説明、バージョン、ライセンス、対応する MoleditPy・Python・OS、依存パッケージの詳細が開きます。
4. インストーラーを閉じます。追加・更新したプラグインが読み込まれます。

状態は *Not Installed*、*Up to date*、*Update Available*、*Newer*（手元の方がレジストリより新しい）、*Incompatible*、*Disabled*、*Stale*、*Not in Registry* です。無効化したプラグインも一覧に表示されます。

**Update All** は更新のあるプラグインをすべて更新し、**Refresh** はレジストリを読み直します。ウィンドウ上部には、使用中の MoleditPy と PyPI の最新版のバージョンが表示されます。新しい版があると **Copy upgrade command** が現れます。

**Check for updates at startup** で起動時の確認を切り替えます。有効にするかは最初に一度だけ尋ねられます。更新できるものがあるときだけ知らせます。

### 依存パッケージ

詳細画面で、必須とオプションのパッケージがインストール済みかを確認できます。**Copy install command** と **Copy optional install command** は、不足分の `pip install` コマンドをコピーします。必須パッケージが不足しているプラグインを新規インストールするときは確認されます。オプションのパッケージがなくてもインストールできます。依存パッケージのライセンス条件は、プラグインと異なる場合があります。

### 互換性と安全性

- プラグインが使用中の MoleditPy・Python・OS に対応していない場合は、警告して続行するか尋ねます。
- ダウンロードしたファイルは、レジストリの SHA256 チェックサムと照合します。一致しない場合はインストールを中止します。レジストリにチェックサムがない場合は、事前に確認します。
- フォルダー型プラグインを更新しても `settings.json` は保持されます。更新に失敗した場合は、以前のインストールと設定を復元します。
- ダウンロードは 100 MiB まで、展開後は 256 MiB・10,000 項目までです。

### 公開終了したプラグイン

レジストリで公開終了になったプラグインがインストールされている場合は、**Stale**、または **Stale (Disabled)** と表示されます。レジストリに後継が登録されていれば、ツールチップと詳細にその名前を表示します。Stale のプラグインは **Update All** の対象外です。手動での再インストールと削除（詳細画面の **Delete Plugin**）はできます。自動で移行することはありません。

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

## 2. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Python Console (日本語)](./Plugin-Python-Console-JP) — 組み込み対話型スクリプト環境
- [Plugin: Settings Saver (日本語)](./Plugin-Settings-Saver-JP) — 設定プリセット管理

-----

*このページは **Plugin Installer v2026.12.16** を対象に、2026-12-16 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
