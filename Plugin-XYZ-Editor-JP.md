# Plugin: XYZ Editor (日本語)

**XYZ Editor** は、3D 構造の原子を元素記号と X, Y, Z 座標の表で表示し、編集できるプラグインです。表の選択は 3D ビューと連動します。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/XYZ_Editor`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ XYZ Editor...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PyVista, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 原子の選択

`3D Edit ▸ XYZ Editor...` を開きます。

- 3D ビューの原子をクリックすると対応する行を選択します。行を選ぶと、その原子を黄色で強調表示します。**Ctrl** を押すと選択に追加できます。
- **Select whole molecule on 3D click**: 配位子や溶媒分子など、つながったフラグメント全体を 1 回のクリックで選択します。
- **Box Selection**: 3D ビューで矩形をドラッグして選択します。有効な間はカメラを回転できません。
- **Unselect** で選択を解除します。

-----

## 2. 表の編集

表の編集は **Apply to View** を押すまで反映されません。

- 座標（有限の数値のみ）と元素記号を編集できます。`Ag*` のように元素でない記号はカスタムラベルとして扱い、プロジェクトに保存します。
- **Add Atom** で行を追加します。
- **Remove Selected**（または **Delete** キー）で行を削除します。

エディタの外で分子が変わると表を再読み込みし、未反映の編集は失われます。

-----

## 3. 分子の編集

次の操作はすぐに分子へ反映されます。

- **Adjust H**: 選択した原子（または分子全体）の不足している水素を追加し、余分な水素を削除します。C-H 結合の削除でラジカルになった原子には水素を戻し、結合距離に残った切り離し済みの水素は削除します。対象のラジカルはすべて飽和されるため、変更したい原子だけを選択してください。
- **Duplicate**: 選択した原子（または分子全体）を、**Offset** の X, Y, Z だけずらして複製します。
- **Delete Atoms**: 選択した原子とその結合を削除します。表の未反映の編集も一緒に反映されます。

-----

## 4. 出力

- **Save as XYZ...** で表を `.xyz` ファイルに保存します。
- **Copy to Clipboard** で同じ XYZ テキストをコピーします。

-----

## 5. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Paste XYZ (日本語)](./Plugin-Paste-XYZ-JP) — クリップボードからの直交座標貼り付け
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — テーブル操作による結合次数・結合長編集
- [Plugin: Charge Editor (日本語)](./Plugin-Charge-Editor-JP) — 原子ごとの形式電荷・ラジカル指定

-----

*このページは **XYZ Editor v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
