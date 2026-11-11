# プラグイン: Gaussian FCHK Loader

> **引退しました。** このプラグインは Plugin Installer に表示されなくなりました。後継の [Gaussian Result Analyzer](https://github.com/HiroYokoyama/moleditpy_gaussian_result_analyzer) を使用してください。インストール済みの場合、Plugin Installer に移行先として表示されます。以下は旧版の記録です。

**Gaussian FCHK Loader** は、MoleditPy で Gaussian のフォーマット済みチェックポイントファイル（`.fchk`, `.fch`, `.fck`）を開いた際に内部データを自動検知し、内容に応じて Gaussian Freq Analyzer または Gaussian MO Analyzer へと適切に振り分ける（ディスパッチする）プラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) 内に同梱 (`plugins/Gaussian_FCHK_Loader`) |
| 作者 | HiroYokoyama |
| 対応OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー位置 | なし（拡張子関連付けハンドラーとして優先度 100 で自動常駐） |
| 追加依存関係 | なし（MoleditPy 環境の PySide6 を使用） |

全カタログは [Official Plugins (JP)](./Official-Plugins-JP) を参照してください。

-----

## 1. インテリジェント・ディスパッチャーとしての役割

本プラグインは独立した UI ウィンドウを持たず、バックグラウンドの制御役として機能します：
- `.fchk`, `.fch`, `.fck` の拡張子に対して高い優先度（`priority = 100`）でファイルオープンハンドラーを登録。
- ドラッグ＆ドロップや `File ▸ Open` でファイルが開かれた際、ファイル先頭のデータブロックを高速スキャン。
- 含まれるデータタイプに応じて自動振り分け：
  - **振動数データが含まれる場合**: **Gaussian Freq Analyzer** を自動起動。
  - **分子軌道・基底関数データが含まれる場合**: **Gaussian MO Analyzer** を自動起動。
  - **両方のデータが含まれる場合**: どちらの解析ツールで開くかをユーザーに問い合わせる選択ダイアログを簡潔に表示。

-----

## 2. スムーズなファイル連携

- 開こうとしている `.fchk` ファイルが構造最適化＋振動数計算の結果なのか、分子軌道解析用の単一点計算なのかを事前に意識することなく、ファイルをドロップするだけで最適なツールが立ち上がります。
- 複数のプラグインが同一の拡張子を取り合う競合を回避し、一貫性のある快適な操作性を保ちます。

-----

## 利用上の注意

解析画面を開くと既存の解析ドックを置き換えます。計算が停止待ちの場合は完了後に再試行してください。起動エラーはメッセージに表示します。

-----

## 3. 関連ページ

- [Official Plugins (JP)](./Official-Plugins-JP) — プラグイン全カタログ
- [プラグイン: Gaussian Freq Analyzer](./Plugin-Gaussian-Freq-Analyzer-JP) — `.fchk` からの振動数・IR 解析
- [プラグイン: Gaussian MO Analyzer](./Plugin-Gaussian-MO-Analyzer-JP) — `.fchk` からの分子軌道アイソサーフェス描画
- [プラグイン: Gaussian Input Generator Pro](./Plugin-Gaussian-Input-Generator-Pro-JP) — Gaussian 計算入力の作成

-----

*このページは **Gaussian FCHK Loader v2026.10.19** を対象に、2026-10-19 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
