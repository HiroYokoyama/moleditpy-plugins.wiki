# プラグイン: Gaussian FCHK Loader

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian FCHK Loader** は、Gaussian の formatted checkpoint ファイル（`.fchk`, `.fch`, `.fck`）を開き、Gaussian Freq Analyzer または Gaussian MO Analyzer に渡すプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/_old/Gaussian_FCHK_Loader`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | `Plugin ▸ Gaussian FCHK Loader`、および `.fchk`・`.fch`・`.fck` ファイルを開く操作 |
| 追加依存関係 | なし（MoleditPy 環境の PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. checkpoint ファイルを開く

`.fchk`、`.fch`、`.fck` ファイルを開くか、ドロップします。この拡張子は 2 つの解析プラグインより先にローダーが受け取り、インストールされているものに応じて振り分けます。

- 両方ある場合は、**Frequency Analysis (IR/Vib)** か **MO Analysis (Orbitals)** をダイアログで選びます。
- 片方だけの場合は、そのまま開きます。
- どちらもない場合は、警告を表示します。

解析を開くと、開いている解析パネルは置き換わります。計算が停止中の場合は、終わってからもう一度実行してください。起動時のエラーはメッセージで表示します。

-----

## 2. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — `.fchk` からの振動数・IR 解析
- [プラグイン: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer-JP) — `.fchk` からの分子軌道アイソサーフェス描画
- [プラグイン: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) — Gaussian 計算入力の作成

-----

*このページは **Gaussian FCHK Loader v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
