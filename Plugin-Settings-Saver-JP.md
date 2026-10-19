# Plugin: Settings Saver (日本語)

**Settings Saver** は、描画スタイル、カラーマップ、結合半径、計算条件などのMoleditPyの各種設定を名前付きプリセットとして保存・切り替え・エクスポートし、さらにプロジェクトファイル内部へ個別設定を埋め込むことができる設定管理プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Settings_Saver`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `Settings ▸ Presets...` |
| 追加依存パッケージ | なし (Python標準ライブラリおよび PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **名前付きプリセット管理**:
  - 現在のビューポート設定やスタイルを「論文用ハイコントラスト」「発表用ダーク」「コンパクト球棒」などの名前をつけて保存可能。
  - アプリを再起動することなく、ワンクリックで設定を即座にホットリロード反映できます。
- **プロジェクト埋め込みモード**:
  - プロジェクトファイル（`.pmeprj`）ごとに固有の表示設定を埋め込むことができ、他の共同研究者がファイルを開いた際にも作者が意図した通りのビジュアルで表示させることができます。
  - 「常にプロジェクトに設定を保存」オプションを有効にすると、グローバルの個人設定を汚染することなくプロジェクト単位でスタイルを管理できます。
- **インポート／エクスポート**:
  - プリセットを単独のJSONファイルとしてエクスポートし、チームメンバー間で共有したり別PCへ移行したりできます。
- **設定キーの詳細インスペクタ**:
  - 各種設定のキー、値、型を一覧テーブルで確認できます。

-----

## 2. 基本的な操作手順

1. MoleditPyの表示設定（背景色、原子半径、結合の太さなど）をお好みの状態に調整します。
2. `Settings ▸ Presets...` を開きます。
3. **Save Current as Preset...** をクリックし、分かりやすい名前を付けて保存します。
4. 以前の設定に戻す際は、リストからプリセットを選んで **Load Preset** をクリックします。
5. （任意）特定プロジェクトに表示設定を固定したい場合は、ダイアログで **Embed in Project** を有効にして保存します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Metadata Saver (日本語)](./Plugin-Metadata-Saver-JP) — 保存時のメタデータ・追跡情報埋め込み
- [Plugin: Advanced Rendering (日本語)](./Plugin-Advanced-Rendering-JP) — PBRライティングと影の設定
- [Plugin: Atom Colorizer (日本語)](./Plugin-Atom-Colorizer-JP) — 元素カラーパレットのカスタマイズ

-----

*このページは **Settings Saver v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
