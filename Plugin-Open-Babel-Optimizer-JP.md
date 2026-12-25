# Plugin: Open Babel Optimizer

既存の3D構造を MMFF94s、MMFF94、UFF、GAFF、Ghemical で最適化します。原子の一覧と結合関係は保持されます。本体の通常の変換や Direct モードには、このプラグインは不要です。GAFF と Ghemical は、パラメータのない結合や原子を含む分子を受け付けません。

| | |
| :--- | :--- |
| リポジトリ | [moleditpy_openbabel_optimizer](https://github.com/HiroYokoyama/moleditpy_openbabel_optimizer) |
| 対応 OS | Windows、macOS、Linux、WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応 MoleditPy | `>=5.0.0, <6.0.0` |
| プラグインのライセンス | GPL-2.0-or-later |
| エンジンの依存パッケージ | `openbabel>=3.2.1,<3.3` |
| メニュー | **Optimize 3D**、設定は **Settings → Open Babel Optimizer...** |

**Plugin Manager** で公開版のZIPをインストールします。エンジンを実行するPython環境に Open Babel を導入してください。

```sh
python -m pip install "openbabel>=3.2.1,<3.3"
```

pip版の本体では、既定で現在のPythonを使います。WindowsのPortable版やmacOSのアプリバンドルでは、別途インストールしたPythonをプラグインの設定で選択してください。環境変数 `MOLEDITPY_OPENBABEL_PYTHON` でも絶対パスを指定できます。

力場は **Optimize 3D** のほかの手法と一緒に並びます（ボタンを右クリックして選びます）。**Settings → Open Babel Optimizer...** では、**Python** の実行ファイルと **Maximum iterations**（既定値 1000）を設定します。

Open Babel は別プロセスで動作します。Cancel でそのプロセスを終了し、処理の失敗時や不正な最適化結果が返された場合は分子を変更しません。選択した力場が対象分子に必要なパラメータを持っている必要があります。GAFF と Ghemical には遊離のイオンや単独の原子のパラメータがないため、その位置はおおよそのものです。位置が重要なときは MMFF94 か UFF を使ってください。

旧環境から切り替える場合、`openbabel-wheel` と `openbabel` は同じインポート名を使うため、先に `openbabel-wheel` をアンインストールしてください。

[公式プラグイン一覧](./Official-Plugins-JP) · [English](./Plugin-Open-Babel-Optimizer)

*このページは **Open Babel Optimizer v1.0.2** を対象に、2026-12-23 に最終更新されました。*
