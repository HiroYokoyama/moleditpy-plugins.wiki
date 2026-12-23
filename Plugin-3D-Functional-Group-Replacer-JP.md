# Plugin: 3D Functional Group Replacer (日本語)

**3D Functional Group Replacer** は、3Dビュー上で選択した任意の原子（水素原子や末端基など）を、結合配向の自動整列および親分子を固定した力場構造緩和（MMFF94 / UFF）を行いながら官能基へと置換できる対話型の3D分子編集プラグインです。

> [!WARNING]
> **v2.1.2 以前をお使いの方は v2.1.3 へ更新してください。** 結合を距離から決めた構造（XYZ から読んだ金属錯体、「Skip chemistry」）では、置換のときに他の原子にも水素が付き、フェニル配位子がシクロヘキシルになっていました。以前のバージョンで編集した金属錯体は、原子の数を確認してください。

| | |
| :--- | :--- |
| リポジトリ | [`moleditpy_3d_functional_group_replacer`](https://github.com/HiroYokoyama/moleditpy_3d_functional_group_replacer) |
| 作者 | HiroYokoyama |
| 対応 OS | Windows, macOS, Linux, WSL |
| 対応 Python | `>=3.9` |
| 対応MoleditPy | `>=5.0.0, <6.0.0` |
| プラグイン本体のライセンス | LGPL-3.0-or-later |
| メニュー配置 | `3D Edit ▸ 3D Functional Group Replacer...` |
| 追加依存パッケージ | `rdkit`, `PySide6` |

全プラグインの一覧は [Official Plugins (日本語)](./Official-Plugins-JP) を参照してください。

-----

## 1. 主な機能

- **デフォルトでの3D対話ピッキング**:
  - 3Dビューポート上の原子をクリックするだけで置換対象として選択可能。インデックス番号の暗記やモード切り替えの手間が不要です。
- **ネイティブ準拠の3D選択ラベル**:
  - 選択した原子に MoleditPy ネイティブ編集機能と同仕様の黄色い `"1"` ラベルが自動追従表示されます。選択解除や置換、ダイアログを閉じた際には自動で消去されます。
- **60種類以上の厳選官能基ライブラリ**:
  - アルキル・脂肪族、アルケニル・アルキニル、アリール・ヘテロアリール、酸素・カルボニル、窒素・アミン、ハロゲン、硫黄・リン・ホウ素の7カテゴリを網羅。
  - アタッチメント原子 `[*:1]` を用いて隣接原子の結合角を保持したまま置換を適用します。
- **名称・略号・SMILES によるリアルタイム検索**:
  - カテゴリ絞り込みに加え、検索欄への入力（`phenyl`, `amino`, `nitrile`、`CF3`, `COOH`, `OMe`, `tBu` 等の略号、`c1ccccc1`, `C(=O)O`, `C#N` 等の SMILES）で即座に絞り込みが可能。
- **親分子を固定した力場緩和**:
  - 元の結合ベクトルに沿って官能基固有の結合長でアライメントし、周囲との距離が最大となる向きに回転させたうえで、親分子の座標を完全固定した状態で **MMFF94 / UFF 力場最適化** を実行します。構造内の他の分子との重なりも避けます（2.1.3）。
- **Undo/Redo および状態保持への完全対応**:
  - MoleditPy のアンドゥスタック（`Ctrl+Z`）に自動登録され、前回使用したカテゴリや選択設定はセッション間で保持されます。

-----

## 2. 基本的な操作手順

1. MoleditPy で分子を開き、`3D Edit ▸ 3D Functional Group Replacer...` を開きます。
2. カテゴリや検索欄で置換先の官能基を選びます。
3. **Replace terminal hydrogen** は既定でオンです。水素をクリックして結合方向を選ぶか、重原子をクリックして付属する末端水素を対象にします。末端水素がなくても空いた原子価がある重原子（Bond Editor や XYZ Editor で C-H 結合を削除して生じたラジカルなど）には官能基を直接結合します。どちらもない場合は、その旨が表示されます。
4. 原子自体を置換したい場合は、このチェックを外します。重原子を置換すると付属する末端水素も削除します。
5. **Click to select** では対象を選び、**Replace Selected Atom** を押します。**Click to replace** では選んだ官能基をクリックごとに即時適用します。
6. **Relax group 3D geometry (MMFF/UFF)** で親分子を固定した緩和を行います。各置換は **Ctrl+Z** で戻せます。

-----

## 利用上の注意

**Replace terminal hydrogen** は既定でオンです。重原子をクリックすると、結合している末端水素のうち原子インデックスが最小のものを対象にします。末端水素がなく空いた原子価がある重原子には、隣接原子と反対の方向へ官能基を結合し、ステータスバーに「Attached <group> to atom N」と表示します。結合方向を選ぶには明示的な水素をクリックし、クリックした原子を置換するには設定をオフにします。

**Click to select** で対象を選んで **Replace Selected Atom** を押すか、**Click to replace** で官能基を即時適用します。設定を変えると選択を解除します。官能基、クリックモード、水素、緩和の設定は `settings.json` に保存します。

-----

## 3. 関連項目

- [Official Plugins (日本語)](./Official-Plugins-JP) — 公式プラグインカタログ
- [Plugin: Group Template (日本語)](./Plugin-Group-Template-JP) — 2D構造用置換基パレット
- [Plugin: Bond Editor (日本語)](./Plugin-Bond-Editor-JP) — テーブル操作による結合次数・結合長編集
- [Plugin: XYZ Editor (日本語)](./Plugin-XYZ-Editor-JP) — 原子座標テーブルエディタ

-----

*このページは **3D Functional Group Replacer v2.1.3** を対象に、2026-12-24 に最終更新されました。最新のバージョンは [`REGISTRY/plugins.json`](https://github.com/HiroYokoyama/moleditpy-plugins/blob/main/REGISTRY/plugins.json) を参照してください。*
