# Plugin: Paste XYZ (日本語)

**Paste XYZ** は、論文、計算化学出力ログ、Webデータベース等からコピーした直交座標テキスト（XYZ形式）をクリップボードから直接貼り付け、MoleditPy内に即座に3D分子構造を生成・ロードするプラグインです。

> [!WARNING]
> **v2026.12.23 以前をお使いの方は v2026.12.24 へ更新してください。** PDF から写したテキストなどで読めない行があると、メッセージなしで飛ばしていたため、原子が欠けることがありました。原子数を確認してください。
>
> **v2026.10.19 以前をお使いの方は v2026.12.23 へ更新してください。** 以前のバージョンでは、貼り付けたイオンが、電荷を尋ねることなく、単結合だけの中性分子として読み込まれていました。そこから作った入力ファイルの電荷と多重度を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Paste_XYZ`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `File ▸ Paste XYZ...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **柔軟なテキストパース**: ヘッダー行、原子数行、エネルギーコメント、空行などを自動判別して読み飛ばし、`元素記号 X Y Z`（例: `C  0.000  0.000  0.000`）のパターンを確実に抽出します。
- **クリップボード自動読み出し**: ダイアログを開いた際、システムクリップボードにテキストが存在すれば自動的にテキスト入力欄へ挿入されます。
- **結合トポロジーの自動判定**: 抽出された3D座標に基づき、共有結合半径の閾値を用いて化学結合を自動生成します。File > Open と同じく、まず電荷 0 を試し、合わなければ電荷を尋ねます。本体の XYZ 読み込み設定も有効です（2026.12.23）。
- **入力内容の検証**: 読み込み前に抽出された原子数や元素リストを確認でき、不正な行や座標エラーを事前に防止します。

-----

## 2. 基本的な操作手順

1. 論文や計算ログから分子のXYZ直交座標をクリップボードにコピーします。
2. MoleditPyのメニューから `File ▸ Paste XYZ...` を選択します。
3. ダイアログに自動挿入されたテキストを確認（必要に応じて編集）します。
4. **OK** をクリックすると、3Dビューポートに分子が生成されます。

-----

## 利用上の注意

複数フレームの XYZ テキストは最初のフレームを貼り付けます。宣言した原子数と座標レコード数が一致し、座標が有限である必要があります。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 座標テーブルの直接編集とXYZ操作
- [Plugin: Paste from ChemDraw (日本語)](./Plugin-Paste-from-ChemDraw-JP) — ChemDrawからのクリップボード直接貼り付け
- [Plugin: OpenBabel Conversion Tool (日本語)](./Plugin-OpenBabel-Conversion-Tool-JP) — 多様なファイル形式の変換・読み込み

-----

*このページは **Paste XYZ v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
