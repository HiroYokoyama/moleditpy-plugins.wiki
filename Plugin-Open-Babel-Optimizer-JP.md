# Plugin: Open Babel Optimizer

既存の3D構造を MMFF94s、MMFF94、UFF、GAFF、Ghemical で最適化します。原子の一覧と結合関係は保持されます。本体の通常の変換や Direct モードには、このプラグインは不要です。GAFF と Ghemical は、パラメータのない結合や原子を含む分子を受け付けません（1.0.2）。

> [!WARNING]
> **v1.0.1 以前をお使いの方は v1.0.2 へ更新してください。** 以前のバージョンでは、GAFF と Ghemical が、パラメータのない結合を約 1.1 Å に縮めたまま成功と表示していました（SiMe4 の Si-C が 1.87 Å ではなく 1.18 Å になる。イミダゾール、カフェイン、チオフェン、ニトロ化合物なども該当）。該当する構造は UFF か MMFF94 で最適化し直してください。

| | |
| :--- | :--- |
| リポジトリ | [moleditpy_openbabel_optimizer](https://github.com/HiroYokoyama/moleditpy_openbabel_optimizer) |
| 対応 OS | Windows、macOS、Linux、WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応 MoleditPy | `>=5.0.0, <6.0.0` |
| プラグインのライセンス | GPL-2.0-or-later |
| エンジンの依存パッケージ | `openbabel>=3.2.1,<3.3` |
| メニュー | **Optimize 3D**、設定は **Settings → Open Babel Optimizer...** |

Plugin Manager で公開版のZIPをインストールします。エンジンを実行するPython環境に Open Babel を導入してください。

```sh
python -m pip install "openbabel>=3.2.1,<3.3"
```

pip版の本体では、既定で現在のPythonを使います。WindowsのPortable版やmacOSのアプリバンドルでは、別途インストールしたPythonをプラグインの設定で選択してください。環境変数 `MOLEDITPY_OPENBABEL_PYTHON` でも絶対パスを指定できます。

Open Babel は別プロセスで動作します。Cancel でそのプロセスを終了し、処理の失敗時や不正な最適化結果が返された場合は分子を変更しません。選択した力場が対象分子に必要なパラメータを持っている必要があります。

旧環境から切り替える場合、`openbabel-wheel` と `openbabel` は同じインポート名を使うため、先に `openbabel-wheel` をアンインストールしてください。

[公式プラグイン一覧](./Official-Plugins-JP) · [English](./Plugin-Open-Babel-Optimizer)

*このページは **Open Babel Optimizer v1.0.2** を対象に、2026-12-23 に最終更新されました。*
