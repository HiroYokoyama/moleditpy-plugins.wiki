# Plugin: XYZ Editor (日本語)

**XYZ Editor** は、原子の直交座標（X, Y, Z）、元素記号、カスタムラベル、ゴースト原子などをスプレッドシート形式のテーブルで一覧・直接編集し、MoleditPyの3Dビューポートと双方向に同期できる高機能エディタプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/XYZ_Editor`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9, <3.15` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ XYZ Editor...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PyVista, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **3Dビューポートとの双方向同期・選択**:
  - 3Dビューポート上の原子をクリックすると、テーブル上の対応行が自動選択されスクロールします。
  - テーブルの行を選択すると、3Dビュー上の該当原子に黄色のハイライト球が表示されます。
  - **矩形範囲選択（Box Selection）**: 3D画面上をドラッグして矩形領域内の原子を一括選択可能。
  - **フラグメント一括選択**: 「Select whole molecule on 3D click」を有効にすると、配位子や対イオン、溶媒分子など共有結合で繋がったひと塊の分子全体をワンクリックで選択できます。
- **座標・元素記号の編集**:
  - X, Y, Z の数値をテーブルセルで直接編集。
  - 元素記号の変更やカスタム表示ラベル（ゴースト原子用など）の設定。
  - **Apply to View** を押すことで、編集内容をメインの3D分子モデルに反映。
- **構造変更・編集機能**:
  - **Adjust H（水素の最適化）**: 選択原子（または分子全体）に対し、適切な3D立体配置で不足している水素を自動付加、または余分な水素を削除します。C-H 結合の削除でラジカルになった原子には水素を戻し、結合距離に残った切り離し済みの水素は重複させずに削除します。対象範囲のラジカル原子はすべて飽和されるため、残したいラジカルがある場合は調整する原子だけを選択してください。
  - **Duplicate（複製・オフセット移動）**: 選択した原子グループや分子全体を、指定したオフセット距離 $(\Delta X, \Delta Y, \Delta Z)$ で複製します。
  - **Delete Atoms**: 選択した原子および関連する結合を即座に削除します。
- **入出力**:
  - **Save as XYZ...**: 編集後の座標テーブルを直接 `.xyz` ファイルとして保存。
  - **Copy to Clipboard**: 表計算ソフト等へ貼り付け可能なタブ区切りテキストとしてクリップボードへコピー。

-----

## 2. 基本的な操作手順

1. `3D Edit ▸ XYZ Editor...` を開きます。
2. テーブルに原子番号、記号、X, Y, Z 座標が一覧表示されます。
3. 3Dビューポートまたはテーブルから対象の原子を選択します。
4. 座標値の入力、水素の調整（Adjust H）、原子の複製（Duplicate）などを行います。
5. **Apply to View** をクリックして3Dビューポートに変更を適用します。

-----

## 利用上の注意

座標編集では分子の原子プロパティを保持し、有限値を指定します。原子インデックスが変わった場合は表を再読み込みしてください。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Paste XYZ (日本語)](./Plugin-Paste-XYZ-JP) — クリップボードからの直交座標貼り付け
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — テーブル操作による結合次数・結合長編集
- [Plugin: Charge Editor (日本語)](./Plugin-Charge-Editor-JP) — 原子ごとの形式電荷・ラジカル指定

-----

*このページは **XYZ Editor v2026.12.10** を対象に、2026-12-10 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
