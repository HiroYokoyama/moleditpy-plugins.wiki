# Plugin: OpenBabel Conversion Tool (日本語)

**OpenBabel Conversion Tool** は、[OpenBabel](http://openbabel.org/) (`pybel`) を利用して MoleditPy の対応ファイルフォーマットを大幅に拡張し、100種類以上の化学ファイル形式のドラッグ＆ドロップ読み込みおよび相互エクスポートを可能にするプラグインです。

> [!WARNING]
> **v2026.11.03 以前をお使いの方は v2026.12.24 へ更新してください。** SMILES、InChI、水素のない 2D 図面を、平面のまま、または全原子が 1 点に重なったまま、水素なしで 3D 構造として読み込んでいました。このようなファイルから作った入力は、原子の数を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_openbabel_converter`](https://github.com/HiroYokoyama/moleditpy_openbabel_converter) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.10, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | GPL-2.0-or-later |
| メニュー配置 | `File ▸ Export ▸ Export via OpenBabel...` (ファイルD&Dおよびオープン処理にも自動登録) |
| 追加依存パッケージ | `openbabel>=3.2.1,<3.3` |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

このプラグインは、Python環境にインストールしたMoleditPyで使用してください。Portable版の実行ファイルやmacOSのアプリバンドルでは、Pythonの変換用ワーカーを実行できません。

-----

## 1. 主な機能

- **膨大なフォーマットへの対応**: OpenBabel が備える多種多様なドライバと連携し、PDB、CIF、InChI、SMILES、CML、Mol2、CDX、CDXML、各種量子化学計算ログ（GAMESS、Gaussian、NWChem等）を直接インポート・エクスポートできます。
- **ドラッグ＆ドロップ自動変換**: MoleditPyのファイルドロップハンドラに登録され、OpenBabel対応拡張子のファイルをウィンドウ内にドロップするだけで自動的に変換・ロードされます。
- **複数分子セレクター**: 複数の構造を含むファイル（トラジェクトリなど）を読み込む場合、ダイアログで分子リスト（タイトルやインデックス）から選択して開くことができます。MoleditPy 4.11.0 以降では `.sdf` はアプリ本体（独自の分子セレクターあり）が扱い、それより前のバージョンでは引き続きプラグインが扱います。
- **相互エクスポート**: `File ▸ Export ▸ Export via OpenBabel...` から、現在編集中の分子をOpenBabel対応の任意の形式に書き出せます。
- **Unicodeパス安全処理**: Windows環境のOpenBabelで日本語や特殊文字を含むパスが開けない問題を、内部一時キャッシュ機構により自動回避します。

-----

## 2. 主な対応拡張子

| 拡張子 | フォーマット概要 |
| :--- | :--- |
| `.cml` | Chemical Markup Language |
| `.mol2` | Tripos Mol2 形式 |
| `.pdb` / `.ent` | Protein Data Bank 座標ファイル |
| `.sdf` | Structure-Data File（MoleditPy 4.11.0 より前のみ。4.11.0 以降は本体のセレクターで開きます） |
| `.smi` / `.smiles` | SMILES 表記ファイル |
| `.inchi` | IUPAC International Chemical Identifier |
| `.log` / `.out` | 量子化学計算出力ログ |

-----

## 利用上の注意

公開 ZIP を Plugin Manager でインストールしてください。Open Babel は別の Python プロセスで実行し、エディタ内では読み込みません。起動時・プラグイン再読み込み時の対応形式の確認はダイアログを表示せずに行います。実際の変換時は進捗と Cancel を表示します。2026.12.24 から、線形表記と水素のない 2D 図面には、水素付きの 3D 構造を生成します（重原子 300 個まで。最適化はしておらず、ステータスバーに表示します）。読み込みは文書全体を置き換えます。先に未保存の変更を確認しますが、元に戻す操作では戻せません。

進捗ダイアログの **Cancel** で停止できます。変換のタイムアウトは30秒で、入出力32 MiB、500分子、1分子あたり10,000原子まで対応します。大きなファイルは分割してから変換してください。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: CIF Viewer (日本語)](./Plugin-CIF-Viewer-JP) — 結晶構造CIFファイル専用ビューア
- [Plugin: Paste XYZ (日本語)](./Plugin-Paste-XYZ-JP) — クリップボードからのXYZ座標クイック貼り付け
- [Plugin: Paste from ChemDraw (日本語)](./Plugin-Paste-from-ChemDraw-JP) — ChemDrawからの直接貼り付け

-----

*このページは **OpenBabel Conversion Tool v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
