# Plugin: Bond Editor (日本語)

**Bond Editor** は、化学結合の追加・削除、結合次数（単結合・二重結合・三重結合・芳香族）の変更、結合長（$\text{\AA}$）の数値調整をテーブルおよび3Dビューポートのインタラクティブなクリック操作で行えるプラグインです。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) に同梱 (`plugins/Bond_Editor`) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ Bond Editor...` |
| 追加依存パッケージ | なし (MoleditPy環境の RDKit, NumPy, PyVista, PySide6 を利用) |

プラグイン全体のカタログは [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **結合情報テーブル**:
  - 分子内のすべての結合を、原子1、原子2、結合種別（Single, Double, Triple, Aromatic）、現在の結合長（$\text{\AA}$）として一覧表示します。
  - ドロップダウンで結合種別を切り替えると、即座にトポロジーが更新されます。
  - 結合長を編集すると、Atom 2 側を結合軸に沿って移動します。値は正の数で指定します。環内の結合の長さは変更できません。
- **Interactive モード**（既定で有効）:
  - 結合を左クリックすると結合次数（単結合・二重結合・三重結合）が順に切り替わり、右クリックでその結合を削除します。
  - 原子から別の原子へドラッグすると、その2原子間に **New bond type** の結合を生成します。原子を単にクリックしても何も変更されず、何もない場所からのドラッグでは従来どおりカメラを回転できます。
  - **Auto-kekulize**（既定で有効）は、編集前に芳香環を単結合・二重結合の交互表記へ変換し、編集後に芳香族性を再認識します。
- **3D click**（Interactive モードが無効のとき）:
  - **Select bond**: 3D画面上の結合を直接クリックすると、テーブル内の該当結合が選択・ハイライトされます。
  - **Create bond**: 3D画面上の2つの原子を順番にクリックすることで、新規結合を即座に生成します。
- **構造ツール**: **Adjust H** は原子価を超えた原子から水素を除き不足分を補います（C-H 結合の削除で生じたラジカルにも水素を戻し、切り離された水素原子は重複させずに削除します。ラジカル原子はすべて飽和されます）。**Estimate Bonds** は3D座標から結合と結合次数を推定し直します（全電荷に合う結合次数が見つからない場合は、すべて単結合にして警告します）。**Kekulize** / **Aromatize** は芳香族表記を切り替えます。
- **結合の削除**:
  - テーブルで結合を選び、**Delete Selected Bonds** ボタン（またはテーブル上で `Delete` キー）を押すと、原子そのものを残したまま結合のみを切断できます。
  - 選択した結合は3D画面でハイライトされます。すべての編集は元に戻せます。

-----

## 2. 基本的な操作手順

1. `3D Edit ▸ Bond Editor...` を開きます。
2. Interactive モードでは、結合をクリックして結合次数を切り替え、右クリックで削除し、2原子間をドラッグして結合を生成します。
3. またはテーブルで結合を選択し、**Type** ドロップダウンから結合次数を変更するか、目標とする結合長（$\text{\AA}$）を入力します。
4. Interactive モードを無効にした場合は **Create bond** クリックモードで、連結したい2つの原子を連続クリックします。
5. 結合次数を変更した後は **Adjust H** で水素数を整えます。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 原子座標テーブルエディタ
- [Plugin: Charge Editor (日本語)](./Plugin-Charge-Editor-JP) — 形式電荷・ラジカル電子エディタ
- [Plugin: Structural Updater (日本語)](./Plugin-Structural-Updater-JP) — 2D編集内容の3D構造への部分的反映

-----

*このページは **Bond Editor v2026.12.24** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
